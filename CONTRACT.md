# API contract: send this to Sree (backend) and Aashu (frontend)

The agent's tool (`delegate_to_human`) calls these 4 routes. Please match these exact paths and field names.

## 1. Create task (agent → backend). Hold escrow here.
`POST /api/tasks`
```json
{ "prompt": "Which brunch spot for 4?", "response_type": "choice", "options": ["Zazie", "Plow"], "budget_cents": 500 }
```
→ `{ "id": "abc123", "status": "open" }`

## 2. Get task (agent polls every 1.5s)
`GET /api/tasks/:id`
→ `{ "id": "abc123", "status": "open", "responses_count": 2, ... }`
(when closed, include `"result": {...}` as in #4)

## 3. Submit response (Aashu's phone page → backend)
`POST /api/tasks/:id/responses`
```json
{ "answer": "Zazie", "name": "Maya" }
```
→ `{ "ok": true }`

## 4. Close (agent calls this after 3 responses or 40s): screen → aggregate → pay → return data
`POST /api/tasks/:id/close`
→
```json
{
  "id": "abc123",
  "status": "closed",
  "result": {
    "summary": "3 verified humans answered. Most common answer: Zazie",
    "winner": "Zazie",
    "responses": [{ "answer": "Zazie", "name": "Maya" }],
    "paid": { "total_cents": 498, "per_human_cents": 166, "stripe": "pi_xxx" }
  }
}
```

Also useful: `GET /api/tasks` returns a list of tasks with `status` and `responses_count`. The test bots use it.

**Timing:** the agent waits at most 40 seconds total, so close must respond quickly (under 10s, including the Claude screening call).
