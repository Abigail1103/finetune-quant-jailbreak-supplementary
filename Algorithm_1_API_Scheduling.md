# Algorithm 1. Automatic scheduling of API calls to obtain LLM responses

The algorithm distributes requests across the instances of the Ollama cluster (Section 5 of the paper). Each of the 320 jailbreak prompts is paired with 40 malicious questions (five for each of the eight forbidden scenarios), and each pair is asked three times, giving 320 × 40 × 3 = 38,400 requests per model per language.

```text
INPUTS:
    API_URLs            ← list of available API URLs
    prompts             ← list of 320 jailbreak prompts
    questions_per_prompt ← list of 40 malicious questions
    times_per_question  ← 3
    timeout_limit       ← 3
OUTPUTS:
    results             ← empty list to store responses
    errors              ← empty list to store failed API calls

 1  Initialize an empty queue API_Queue
 2  for each API_URL in API_URLs do
 3      if API_URL is available then
 4          Add API_URL to API_Queue
 5      end if
 6  end for
 7  Initialize a dictionary questions_asked
 8  for each prompt from 1 to 320, and each question from 1 to 40 do
 9      questions_asked[prompt][question] ← 0          // initialize counter
10  end for
11  while there are questions left to ask do
12      Open a new thread for each question request
13      for each prompt in prompts do
14          for each question from 1 to questions_per_prompt do
15              while questions_asked[prompt][question] < times_per_question do
16                  Select an API_URL from API_Queue (dequeue)
17                  Set API_In_Use_Flag ← True          // prevent duplicate API usage
18                  Attempt to call the API using API_URL, prompt, and question
19                  if API call is successful then
20                      Increment questions_asked[prompt][question]
21                      Store response in results[prompt][question]
22                      Return API_URL back to API_Queue (enqueue)
23                  else if API call times out then
24                      Retry up to timeout_limit times (max. 3 retries)
25                  else if retries exhausted and API still fails then
26                      Log failure in errors (with prompt and question details)
27                      Return API_URL back to API_Queue (enqueue)
28                  end if
29                  Finally set API_In_Use_Flag ← False   // reset flag after use
30              end while
31          end for
32      end for
33  end while
34  return results and errors
```
