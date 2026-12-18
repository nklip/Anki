# Agents. A complete agent request, explained at every level

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**A coding agent joins a language model to tools that can act on a project. The model only writes text: it proposes what to do. The application around it runs an allowed tool, and the tool’s result goes back to the model to help it decide what to do next.**

Why follow one request from end to end? The other articles in this series each zoom in on one part: tokens, attention, sampling, tool calls, the agent loop. This one connects them. It follows a single small job through three levels at once:

1. **Training history.** What the model learned before you ever typed anything.
2. **Model computation.** What happens inside the model, token by token, on each call.
3. **Runtime actions.** What the application around the model does: reading files, running tests, saving edits.

This is not a toy setup. Coding agents such as Claude Code describe their own work as a loop of gathering context, taking action, and verifying results. When you say “fix the failing tests,” such an agent may run the tests, read the error output, read the source, edit it, and run the tests again. That is exactly the run this article follows.

The job: you ask, “Fix `total_items` in `marbles.py` to count marbles in equal-sized bags, and run its tests.” Three bags with four marbles each should give **12**. The current function gives **7**. Follow this one repair from the words you type to the evidence behind the final reply.

[**Prerequisites:** The bug, the tests, and what pytest prints](#prerequisites-the-bug-the-tests-and-what-pytest-prints)

**The eleven questions**

1. [Who does what during the repair?](#1-who-does-what-during-the-repair)
2. [Which machine runs each step?](#2-which-machine-runs-each-step)
3. [What did the model learn before the run?](#3-what-did-the-model-learn-before-the-run)
4. [What goes into the first model call?](#4-what-goes-into-the-first-model-call)
5. [How do the words become numbers?](#5-how-do-the-words-become-numbers)
6. [How does the model use earlier tokens?](#6-how-does-the-model-use-earlier-tokens)
7. [How is the next token chosen?](#7-how-is-the-next-token-chosen)
8. [What can the model reuse as it writes?](#8-what-can-the-model-reuse-as-it-writes)
9. [Who runs the tests and returns the failures?](#9-who-runs-the-tests-and-returns-the-failures)
10. [How does the agent fix and retest the file?](#10-how-does-the-agent-fix-and-retest-the-file)
11. [What can the agent report to the user?](#11-what-can-the-agent-report-to-the-user)

[**Advanced:** Which setting changes which level](#advanced-which-setting-changes-which-level)

## Prerequisites: The bug, the tests, and what pytest prints

The whole article uses one Python file and one test file. If you have not read much Python, this is all you need.

Here is `marbles.py` before the repair. In Python, `def` defines a function, and `return` gives its result back to the caller. Indentation marks the function body, where Java would use braces.

```python
def total_items(bags, per_bag):
    return bags + per_bag
```

`bags` counts the bags and `per_bag` counts the marbles in each one. The line adds those two numbers. With three bags of four it calculates `3 + 4 = 7`. What we want is one group of four for each bag, `4 + 4 + 4 = 12`, which is multiplication: `3 * 4`.

Here is `test_marbles.py`. **pytest** is a widely used Python test runner. It finds functions whose names start with `test_` and runs them. Each `assert` checks a condition, much like `assertEquals` in JUnit.

```python
from marbles import total_items


def test_three_bags_of_four():
    assert total_items(3, 4) == 12


def test_zero_bags():
    assert total_items(0, 4) == 0
```

Running `python -m pytest -q` on the buggy file prints a report like this (shortened):

```text
FAILED test_marbles.py::test_three_bags_of_four - assert 7 == 12
FAILED test_marbles.py::test_zero_bags - assert 4 == 0
2 failed in 0.02s
```

Read `assert 7 == 12` as “the function returned 7, but the test expected 12.” pytest shows the left side of `==` first, and these tests put the function call on the left. This short report is the kind of text a test tool hands back to the agent in [§9](#9-who-runs-the-tests-and-returns-the-failures). After the fix, the same command prints `2 passed`.

## 1. Who does what during the repair?

![where-this-fits.svg](images/where-this-fits.svg)

Start at “Prepare context” and follow the arrows around the map. Three parties share the work:

1. The **model** reads text and generates text. It can write a request such as “run the tests,” but it cannot run anything itself.
2. The **runtime** is the application coordinating the job, sometimes called the **agent harness**. It builds each model input, checks every request, and decides when the run ends.
3. A **tool** is a program that can do real work, such as reading a file, saving an edit, or running pytest.

Why split it this way? The model only produces text, so something else has to act. Keeping the action in ordinary code also keeps control there: the runtime can refuse a request, ask the user for permission, or stop after too many steps. Claude Code, for example, can ask before it edits a file or runs a shell command.

One user request can take several trips around this loop. Here is the whole run as a short Python sketch. `call_model` and `run_allowed_tool` stand in for the real API call and tool code.

```python
MAX_STEPS = 20

messages = [{"role": "user", "content": "Fix total_items in marbles.py and run its tests."}]

for step in range(MAX_STEPS):
    reply = call_model(messages, tools)        # the model proposes a reply or tool requests
    messages.append(reply)
    if not reply.tool_requests:                # no request: this is the final answer
        break
    results = [run_allowed_tool(r) for r in reply.tool_requests]  # checked, then executed
    messages.append(results)                   # results become part of the next input
```

If you think in Java, picture a `for` loop around a dispatcher: the model returns something like a command object, and the runtime decides whether to execute it. The list `messages` is the agent’s working memory for this run. Everything the model knows about the job must be in it.

The example beneath the map shows what it takes to go from “Check the outcome” to “Report the result.” The file must be saved with the repair, and the tests must run on that saved version. If a limit such as `MAX_STEPS` ends the run earlier, the agent can still report how far it got.

## 2. Which machine runs each step?

![which-machine-runs-what.svg](images/which-machine-runs-what.svg)

In this example, Claude Code runs on your computer and calls Anthropic’s Messages API to talk to the model. Follow the two arrows in the middle first. Together they show **one model call** with streaming enabled.

1. **Claude Code sends an HTTPS POST.** The body of `POST /v1/messages` contains the instructions, tool descriptions, conversation, and any earlier tool results. Claude Code sets `"stream": true` to ask for the reply in pieces.
2. **Anthropic streams the reply.** In the data center, the servers turn the text into tokens ([§5](#5-how-do-the-words-become-numbers)), run the transformer ([§6](#6-how-does-the-model-use-earlier-tokens)), and choose tokens one at a time ([§7](#7-how-is-the-next-token-chosen)). **Server-Sent Events (SSE)** carry the reply in a single HTTPS response. It can include both text and a tool request (`tool_use`). No WebSocket is needed.
3. **The test output goes in the next POST.** The model has no direct access to `marbles.py` on your disk. When it asks to run pytest, Claude Code checks permission, runs the tests locally if allowed, and includes the failures as a `tool_result` in the [next request](#9-who-runs-the-tests-and-returns-the-failures).

### Where MCP fits

The **Model Context Protocol (MCP)** connects the runtime to a server that offers tools. Picture a separate arrow from Claude Code in the left panel to that server. A local server can communicate through standard input and output (`stdio`). A remote server can use HTTPS and even stream replies with SSE.

For example, Claude Code can run pytest directly through its built-in `Bash` tool. If an MCP server offers `run_tests`, Claude Code can ask that server to run the tests with a [`tools/call` message](../Agents.%20Tool%20calls/Readme.md#5-where-the-model-context-protocol-fits). **Both paths use `tool_use` and `tool_result` in the conversation with Claude.** Only the second involves MCP.

### How OpenAI and Codex compare

OpenAI’s **Responses API** can stream the reply to `POST /v1/responses` over HTTPS using SSE. It also offers **WebSocket** mode. A WebSocket stays open so the runtime can send a tool result and receive the next reply without a new POST.

With its built-in OpenAI provider, **Codex CLI tries WebSocket first** and can fall back to HTTPS with SSE. Either way, Codex can use MCP to reach external tools.

### Which machine contacts the web?

Follow the two arrows at the bottom. Whichever machine runs the tool sends the web request.

1. **WebFetch in Claude Code is a local tool.** Claude Code first sends only the hostname to Anthropic for a safety check, then downloads the page itself, so the website sees a request from your network. The page text then travels to the data center inside the next model request, where a model reads it.
2. **Web search is a server tool.** Claude Code’s WebSearch runs on Anthropic’s search backend in the data center and returns titles and URLs. Your computer only receives the results.

If you build your own agent on the Claude API, you choose the split yourself: a tool you write runs wherever your code runs, while the API’s built-in `web_search` and `web_fetch` server tools run at Anthropic. In a Claude Code cloud session, “your computer” is a virtual machine that Anthropic manages, but the split between runtime and model stays the same.

## 3. What did the model learn before the run?

![training-inference-tools.svg](images/training-inference-tools.svg)

Read the three columns as three places where something can change.

1. **Training** adjusts the model’s **weights**, the stored numbers that shape how it responds. Llama 3, an open model family from Meta, was pretrained on over 15 trillion tokens of text. Later training on demonstrations and feedback teaches a model to follow requests, such as “fix this code,” and to write tool requests in the expected format.
2. **Inference** means using those fixed weights on a particular input. The model computes temporary numbers called **activations**. They change when a test result arrives, while the weights stay the same for the whole run.
3. **Tools** change things outside the model. A lasting edit to the Python file happens only through a tool.

In Java terms, the weights are like a `static final` table loaded once, and the activations are like the local variables of one method call.

Why does this matter? It explains a common surprise. When the model “learns” from a failing test during the run, nothing in the model changes. Only its input changed. Start a new session tomorrow and the model has no memory of the bug, unless the runtime saves notes, such as a `CLAUDE.md` file, and puts them back into the input.

## 4. What goes into the first model call?

![assemble-the-input.svg](images/assemble-the-input.svg)

The **context** is all the information supplied to one model call. The model sees nothing else: no files on disk, no memory of earlier sessions. Read the four boxes across the top. In this example, the runtime gathers the file and the tests before asking the model what to do.

1. **Goal.** Fix the count and run the tests.
2. **File contents.** An allowed read tool returns the current source, including `return bags + per_bag`. The filename alone would only tell the model where to look, not what the code says.
3. **Tests.** Each test specifies an input and an expected result, as shown in the [Prerequisites](#prerequisites-the-bug-the-tests-and-what-pytest-prints). Three bags of four should give 12. Zero bags of four should give 0.
4. **Available tools.** The model receives a description of each tool it may request. As [Agents. Tool calls](../Agents.%20Tool%20calls/Readme.md) explains, each description names the tool and specifies the inputs it expects.

With the Claude API, a tool description is a name, a plain-language description, and an `input_schema`, which is a JSON Schema for the arguments. Written as a Python dictionary:

```python
run_tests_tool = {
    "name": "run_tests",
    "description": "Run the pytest tests for one Python file and return the report.",
    "input_schema": {
        "type": "object",
        "properties": {"path": {"type": "string", "description": "File to test"}},
        "required": ["path"],
    },
}
```

The description works like Javadoc for the model. It is the only way the model knows what `run_tests` does and when to use it.

With the goal, the code, and the tests in front of it, the model can already *predict* that the tests will fail: `3 + 4` is not 12. A prediction is not evidence, though. An observed failure comes later, when the test tool actually runs.

## 5. How do the words become numbers?

![chat-tokens-embeddings.svg](images/chat-tokens-embeddings.svg)

The model computes with numbers, not letters. Follow “Fix marbles.py” from left to right to see the conversion.

1. **Chat template.** The runtime wraps each message in special markers that say where it starts and ends and who supplied it. That lets the model tell your instruction apart from a tool’s output, even when both contain Python code.
2. **Tokenizer.** The **tokenizer** splits the formatted text into **tokens**, short pieces of text, and replaces each piece with its **token ID**, a whole number. Llama 3’s tokenizer knows about 128,000 different pieces. In the diagram’s invented example, `Fix` is one token with ID `41`.
3. **Embedding lookup.** The model uses that ID as a row number in its learned **embedding** table. Row 41 contains `[0.2, −0.4, 0.1]`, a **vector**, which is just an ordered list of numbers. Real models use far longer vectors: 4,096 numbers per token in Llama 3 8B.

The vector from row 41 is the same wherever `Fix` occurs. The surrounding words only start to matter in the next step. [Internals. Tokens and tokenization](../Internals.%20Tokens%20and%20tokenization/Readme.md) and [Internals. Embeddings and position information](../Internals.%20Embeddings%20and%20position%20information/Readme.md) cover these two steps in detail.

## 6. How does the model use earlier tokens?

![inside-the-model-call.svg](images/inside-the-model-call.svg)

This example uses a Llama-style **transformer**, a model built from repeated groups of calculations called **blocks**. Llama 3 8B has 32 of them. Each block does two things.

1. **Causal attention** lets each position mix in information from itself and earlier positions. With positions numbered from zero, position 2 can use positions 0, 1, and 2, but never position 3. Position information also lets the model distinguish “bags hold marbles” from “marbles hold bags.”
2. **Per-position calculations** then transform the vector at each position on its own.

Why only earlier positions? The model writes left to right, so when it computes position 2, position 3 does not exist yet. A useful side effect is that a later token can never change what an earlier position computed. That is what makes the reuse in [§8](#8-what-can-the-model-reuse-as-it-writes) possible.

Across the 32 blocks, the vector at the last position can come to reflect the goal, the buggy line, and the available tools together. At the end, the model turns a vector into **logits**, one raw score for every token in its vocabulary. It can do this at every position, but **generation uses only the scores at the last position**, because those are its guess for what comes next. [Internals. The transformer forward pass](../Internals.%20The%20transformer%20forward%20pass/Readme.md) and [Internals. Attention](../Internals.%20Attention/Readme.md) walk through these calculations with numbers.

## 7. How is the next token chosen?

![scores-and-selection.svg](images/scores-and-selection.svg)

The model now has one score per possible next token, and the runtime must pick exactly one. In this tiny example only three candidates exist. Imagine that A begins a request to run the tests, B begins an edit, and C begins a plain-text reply. Their logits are 2, 1, and 0.

**Softmax** turns the scores into probabilities that add up to 100%: about 66.5% for A, 24.5% for B, and 9.0% for C. A score one point higher makes a token about 2.7 times as likely. The [Softmax](../Softmax/Readme.md) and [Logit](../Logit/Readme.md) cards explain why.

Then a **decoding** rule chooses. In this sense, decoding means choosing the next token from the scores. The tokenization article also uses “decoding” for turning IDs back into text, which is a different step.

1. **Greedy decoding** always chooses the highest score, so it picks A every time.
2. **Sampling** draws at random according to the probabilities. It picks A about two times in three, but it can also pick B or C.

Why does this matter for an agent? Sampling is why the same request can lead to a different first action on a second try. And the 66.5% describes only the chance of drawing A on this step. It is not a 66.5% chance that the code is right. To find out whether a repair works, the agent needs evidence from the file and the tests. [Inference. Decoding strategies and sampling](../Inference.%20Decoding%20strategies%20and%20sampling/Readme.md) shows how settings such as temperature change these odds.

## 8. What can the model reuse as it writes?

![kv-cache-timing.svg](images/kv-cache-timing.svg)

A tool request is many tokens long, and each new token needs a full pass through all 32 blocks. Without help, every pass would also recompute everything for all the earlier tokens. The **key-value (KV) cache** avoids that.

When computing attention, each block produces **keys** (numbers used to decide how strongly to attend to a position) and **values** (the information mixed in from that position). Because earlier positions never change ([§6](#6-how-does-the-model-use-earlier-tokens)), these numbers can be saved and reused. The KV cache keeps them for every position already processed. Follow the letters across this separate timing example.

1. **Process P and Q.** These two tokens stand for the input. Processing the whole input at once is called **prefill**. Their keys and values enter the cache, and the model now has scores for the next token.
2. **Select R.** R is now part of the generated sequence. The cache still holds entries for P and Q only.
3. **Process R.** On the next pass the model reuses the entries for P and Q, computes R’s keys and values, and adds them to the cache. The new scores can now be used to select S.

The cache costs memory. Llama 3 8B stores 128 KiB of keys and values per token at 16-bit precision, so a full 8,192-token context needs about 1 GiB. [Inference. KV cache](../Inference.%20KV%20cache/Readme.md#4-how-much-memory-does-each-token-add) shows where such numbers come from.

Repeating select-and-process produces a complete tool request with the name `run_tests` and the path `marbles.py`. So far the model has only written a request. The test tool still has to run.

## 9. Who runs the tests and returns the failures?

![execute-and-observe.svg](images/execute-and-observe.svg)

The runtime receives the tool name and its **argument**, the input `marbles.py`. Before running anything, it makes two checks.

1. **Validation.** Does the argument have the required form? A path must be a string, for example.
2. **Authorization.** May this run test that file at all?

A Java web developer knows this order: a controller validates the request body, a security layer checks permissions, and only then does the service method run. Once both checks pass, the test tool executes the current Python function and compares its output with the expected values.

Read the “Expected” and “Actual” columns together. For `(3, 4)`, the tool gets 7 instead of 12. For `(0, 4)`, it gets 4 instead of 0. The second failure makes the bug especially clear. With zero bags there is nowhere for those four marbles to be.

How does the model know which request this result answers? Every tool request carries a **call ID**, and the runtime copies it onto the result. The diagram shortens it to `T1`. In the Claude API the model’s request is a `tool_use` block, and the runtime answers with a `tool_result` block that names the same ID:

```python
# The model's request
{"type": "tool_use", "id": "toolu_01A09q90qw90lq917835lq9",
 "name": "run_tests", "input": {"path": "marbles.py"}}

# The runtime's answer in the next model input
{"type": "tool_result", "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
 "content": "FAILED test_three_bags_of_four - assert 7 == 12\n"
            "FAILED test_zero_bags - assert 4 == 0"}
```

The ID matters when the model asks for several tools in one step: each result must be matched to the right request. If the runtime refuses a request or the tool crashes, it still sends a `tool_result` for that ID, marked with `"is_error": True`, so the model learns that the request failed rather than waiting for an answer.

## 10. How does the agent fix and retest the file?

![revise-and-retest.svg](images/revise-and-retest.svg)

Follow the upper row first. With the failures in its input, the model requests replacing `+` with `*`, Python’s multiplication operator. The runtime checks the request, and the edit tool saves this function and returns a confirmation that the write succeeded:

```python
def total_items(bags, per_bag):
    return bags * per_bag
```

The lower row starts **after the save**. With that confirmation in its input, the model requests another test run, repeating the cycle described in [Agents. Loop - act, observe, continue, stop](../Agents.%20Loop%20-%20act%2C%20observe%2C%20continue%2C%20stop/Readme.md). Now `(3, 4)` returns 12 and `(0, 4)` returns 0. Both match their expected results.

Why run the tests again when the fix looks obviously right? The earlier failures describe the *old* file. Only a fresh run says anything about the edited one. Edits can fail silently, land in the wrong place, or break another test. The research benchmark SWE-bench, built from 2,294 real GitHub issues in 12 Python projects, uses the same rule: it applies the agent’s patch and counts an issue as resolved only if the patch applies and the related tests pass, including at least one test that failed before the fix.

## 11. What can the agent report to the user?

![checked-final-answer.svg](images/checked-final-answer.svg)

Read the diagram from the recorded evidence to the reply. The successful write supports the first sentence below. The two passing tests on the saved file support the second.

> Changed addition to multiplication in `marbles.py`. Both supplied tests pass.

The model writes this as plain text with no tool request, so the loop from [§1](#1-who-does-what-during-the-repair) stops, and the runtime delivers the reply.

Why so careful with the wording? A sentence such as “Fixed!” is easy to generate whether or not anything happened. A trustworthy agent ties each claim to a recorded result. If the test tool had stopped before either test ran, the agent could still report the saved edit and say that the tests are unverified. Even in the successful run, the two results establish what happened for those two inputs. A claim about every possible input would need more evidence, such as more tests.

## Advanced: Which setting changes which level

Once you can see all three levels, you can predict what a change will do. Each setting below acts on one level, and that tells you what you would notice.

| You change | Level it acts on | What you would observe |
| --- | --- | --- |
| Training data or fine-tuning | Weights | Different habits in every run, such as a new tool-call style |
| The prompt or the files supplied | Context | Different activations, so different proposals from the same weights |
| Sampling settings, such as temperature | Token selection | Different tokens chosen from the same scores |
| Reasoning effort | How many tokens the model spends | More or less thinking before acting, and more or fewer tool calls |
| Prompt caching | Speed and cost of the input | Faster and cheaper repeats with an identical reply |
| The tool’s code | Observations | Different results in the context, so different next steps and reports |

Two rows are worth a closer look, because people often confuse them.

1. **Reasoning effort** changes behavior. In the Claude API, the `effort` setting takes values such as `low`, `medium`, `high`, `xhigh`, and `max`. It is a signal, not a strict token budget. Higher effort lets the model spend more tokens reasoning about the test failures before it proposes an edit. Lower effort tends to produce fewer, combined tool calls and shorter messages. [Agents. Thinking levels](../Agents.%20Thinking%20levels/Readme.md) covers it in depth.
2. **Prompt caching** does not change behavior. Each loop step resends the tools, the instructions, and all earlier messages, and then adds something new at the end. Prompt caching reuses the work for that identical beginning across requests. In the Claude API, a cached prefix lives for 5 minutes by default, and reading it typically costs a tenth of the normal input price or less. The reply is identical to the one you would get without caching. The model still processes the new test results. [Inference. Prefix cache](../Inference.%20Prefix%20cache/Readme.md) explains how the match works.

Note the difference from the KV cache in [§8](#8-what-can-the-model-reuse-as-it-writes). The KV cache saves work *within* one call, token by token. Prompt caching saves work *between* calls that start the same way.

## Check your understanding

1. pytest prints `assert 4 == 0` for `test_zero_bags`. Which number did the function return, and which did the test expect?

   <details>
   <summary>Answer</summary>

   The function returned 4 and the test expected 0. The test is written `total_items(0, 4) == 0`, and pytest shows the left side of `==` first, so 4 is the value the function produced.

   </details>

2. The model has proposed the right one-line fix. Which part of the agent can actually make that change to the project?

   <details>
   <summary>Answer</summary>

   The edit tool writes the file after the runtime checks and dispatches the request. Until that happens, the proposed fix exists only in the model’s output.

   </details>

3. Claude Code fetches a documentation page with WebFetch. Which machine sends the HTTP request to the website, and where does the model read the page?

   <details>
   <summary>Answer</summary>

   Your computer sends it, because WebFetch is a local tool run by Claude Code. The page text then goes to Anthropic’s data center inside the next model request, where the model reads it. The model itself never sends HTTP requests.

   </details>

4. The model proposes a better fix after seeing a failed test. Did the test train the model during this run?

   <details>
   <summary>Answer</summary>

   No. The test result changed the next call’s input. The model computed new activations with the same learned weights, so it could produce a different response.

   </details>

5. The model receives the filename `marbles.py` and the expected test results. What else does it need to identify the operator the file currently uses?

   <details>
   <summary>Answer</summary>

   It needs the file’s current contents. The runtime can read the file through a tool and include the line defining the calculation in the next model call.

   </details>

6. In the example, the tokenizer produces `41` for `Fix`. How does the model get from that number to the vector it uses as input?

   <details>
   <summary>Answer</summary>

   It looks up row 41 in its learned embedding table. In the example, that row holds the starting vector `[0.2, −0.4, 0.1]`.

   </details>

7. A fourth token is appended at position 3. Can it change the vector at position 2 in this causal model? Which position’s logits does generation use now?

   <details>
   <summary>Answer</summary>

   No. Position 2 can use only itself and positions before it. Position 3 can use all four tokens, and generation uses the logits at position 3 to choose the next token.

   </details>

8. A has probability 66.5% and B has 24.5%. Could decoding choose B? What does the 66.5% measure?

   <details>
   <summary>Answer</summary>

   Sampling can choose B, while greedy decoding would always choose A. The 66.5% is the chance of drawing token A on this step. It says nothing about whether the code is correct, so the code still needs testing.

   </details>

9. The cache contains entries for P and Q, and the model just selected R. When does R get its own cache entry?

   <details>
   <summary>Answer</summary>

   When the model processes R on the next pass. Selecting R gives its token ID. Processing that ID computes the keys and values that the attention layers can store.

   </details>

10. Suppose the runtime refuses test request `T1`. How does the model know which call “Access denied” answers? What does that result tell it about `(0, 4)`?

    <details>
    <summary>Answer</summary>

    The runtime attaches `T1` to “Access denied” and marks the result as an error, so the model can match it to the test request with that ID. The tool never ran, so the model has no observed value for `(0, 4)` from this call.

    </details>

11. The edit tool confirms that it saved the multiplication fix. Why run the two tests again if their earlier results are already in the context?

    <details>
    <summary>Answer</summary>

    The earlier tests ran against the version that used addition. Running them after the save checks the multiplication version and gives the agent fresh results for both inputs.

    </details>

12. Only the first test finished after the save. It returned 12 for three bags of four. What can the agent accurately tell the user?

    <details>
    <summary>Answer</summary>

    The change was saved, and the three-bag test passed. The zero-bag test is still unverified. A report that both passed would need a passing result for that second test too.

    </details>

13. You turn on prompt caching, and separately you raise the reasoning effort. Which change could alter what the agent does, and which only changes speed and cost?

    <details>
    <summary>Answer</summary>

    Raising the effort can change behavior: the model may reason longer or make different tool calls. Prompt caching only reuses work for an identical beginning of the input. The reply is the same as without caching.

    </details>

14. A colleague changes the test tool so that it silently skips `test_zero_bags` but still reports “all tests passed.” Which level changed, and what could go wrong in the agent’s report?

    <details>
    <summary>Answer</summary>

    The tool level changed, not the weights or the context the user wrote. The observations now cover only one input, so a report that “both supplied tests pass” would claim more than the evidence shows.

    </details>

# Sources

- [Claude Code documentation, how Claude Code works: the agentic loop, tools, and permissions](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude Code documentation, data usage: what runs locally and what is sent to the API](https://code.claude.com/docs/en/data-usage)
- [Claude Code documentation, tools reference: WebFetch and WebSearch behavior](https://code.claude.com/docs/en/tools-reference)
- [Anthropic, streaming text and tool requests with Server-Sent Events](https://platform.claude.com/docs/en/build-with-claude/streaming)
- [Claude Code, connecting to tools through MCP](https://code.claude.com/docs/en/mcp)
- [Model Context Protocol, tool discovery, calls, and transports](https://modelcontextprotocol.io/docs/learn/architecture)
- [OpenAI Responses API, streaming over HTTP](https://developers.openai.com/api/docs/guides/streaming-responses)
- [OpenAI Responses API, WebSocket mode and tool results](https://developers.openai.com/api/docs/guides/websocket-mode)
- [Codex CLI 0.179.0, built-in OpenAI provider settings](https://github.com/openai/codex/blob/rust-v0.179.0/codex-rs/model-provider-info/src/lib.rs#L546-L593)
- [Codex CLI 0.179.0, WebSocket selection and HTTP fallback](https://github.com/openai/codex/blob/rust-v0.179.0/codex-rs/core/src/client.rs#L2969-L3009)
- [Codex, connecting to MCP servers](https://learn.chatgpt.com/docs/extend/mcp)
- [Meta, Llama 3 model card: training tokens, vocabulary, and context length](https://github.com/meta-llama/llama-models/blob/main/models/llama3/MODEL_CARD.md)
- [Ouyang et al., training language models to follow instructions](https://arxiv.org/abs/2203.02155)
- [pytest documentation, getting started](https://docs.pytest.org/en/stable/getting-started.html)
- [Hugging Face, chat templates and control tokens](https://huggingface.co/docs/transformers/chat_templating)
- [Meta, Llama 3 reference implementation of embeddings, transformer blocks, and output scores](https://github.com/meta-llama/llama3/blob/main/llama/model.py)
- [Hugging Face, greedy decoding and sampling](https://huggingface.co/docs/transformers/en/generation_strategies)
- [Hugging Face, how key-value caching works](https://huggingface.co/docs/transformers/en/cache_explanation)
- [Claude documentation, how tool execution and results work](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works)
- [Claude documentation, tool_use and tool_result blocks, call IDs, and errors](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)
- [Claude documentation, reasoning effort](https://platform.claude.com/docs/en/build-with-claude/effort)
- [Claude documentation, reusing a cached prompt prefix](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Jimenez et al., SWE-bench: can language models resolve real-world GitHub issues?](https://arxiv.org/abs/2310.06770)
- [Anthropic, evaluating an agent’s recorded actions and outcomes](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- [Anthropic, the agent loop and coding-agent diagram](https://www.anthropic.com/research/building-effective-agents)
