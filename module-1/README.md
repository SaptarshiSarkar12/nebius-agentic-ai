## My Raw learnings

### 1. Comparing LLMs

Compared Nemotron 3 Nano and Nemotron 3 Ultra on the same prompt.
Key observations:
- Nano had lower TTFT
- Ultra generated tokens faster
- Ultra produced longer responses
- Ultra showed deeper reasoning
- Nano was more concise

Takeaway: There isn't a universally "better" model. The right choice depends on whether you care more about responsiveness, speed, reasoning depth, output length, or cost.

### 2. LLM apis are stateless

A model does not remember previous interactions. Conversation history is recreated by sending the previous messages back to the model in every request along with the prompt. A request typically contains:
- `model`: An identifier for the model to use for correct routing
- `messages`: A list of messages in the conversation, including the prompt and any previous messages. There are various roles for messages:
  - `system`: Instructions for the model on how to behave
  - `user`: The prompt or question from the user
  - `assistant`: The model's response to the user's prompt
  - `tool`: Responses from external tools or APIs that the model can use to inform its next response
- Sampling parameters: `temperature`, `stream`, `max_tokens`, etc. These parameters control the randomness, diversity, and length of the model's output.

### 3. Temperature and Token Limits

I learned how to:

- enforce maximum output lengths using `max_tokens`
- detect when generation stops because the token limit was reached (`finish_reason = "length"`)
- make model outputs more deterministic by setting `temperature = 0`

Models can occasionally produce slight output variations even at temperature 0.

### 4. Tool Calling

This was a fun part of the course. I learned how to define functions that the model can call when it needs external information or actions.

I also realized that the difficult part is not defining the tool itself. The real engineering challenges start when:
- the model chooses the wrong tool
- arguments are malformed
- the tool call schema is invalid
- execution fails
- responses are incomplete

This is where validation and error handling become important. (Traditional Software Engineering!)

### 5. Observability Metrics

I learned how to measure several useful inference metrics.

#### TTFT (Time To First Token)

The time between sending a request and receiving the first generated token. It matters when you have a user waiting for a response like in a chat application. It is a good measure of responsiveness.

#### End-to-End Latency (E2EL)

The total time taken from request submission until generation completes. This matters especially in agentic workflows where task completion speed is more important than user perception.

#### TPS (Tokens Per Second)

Average number of output tokens generated per second. This matters when someone is reading the response in real-time. Low tps can make the model feel slow even if TTFT is low.

Which metric is most important depends on the use case. For example, in a chat application, TTFT might be more important than E2EL. In an agentic workflow, E2EL might be more important than TTFT.

### 6. Model Cost Analysis

I learned how to estimate inference costs using:
- input tokens
- output tokens

I also learned that some providers support cached tokens, although I have not yet explored how caching statistics are reported and billed across different APIs. Understanding costs is important for application design and scaling. It can also help in choosing the right model for a given use case.

### 7. Mini Project: File and Folder Search Tool

As a final exercise, I built a file/folder search tool and exposed it to the model through tool calling. This allowed the model to retrieve information from the filesystem instead of relying only on its internal knowledge. Notebook: [file-search-agent-exercise.ipynb](file-search-agent-exercise.ipynb).
