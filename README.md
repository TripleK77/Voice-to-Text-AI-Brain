# Myanmar Support Brain — Text and Voice

An n8n customer support workflow for Golden Tech Electronics. Customers can type a question or upload a voice recording. The workflow returns a Burmese reply and, when speech synthesis succeeds, a Base64-encoded WAV file.

For example, a customer can ask **iPhone 15 ရှိလား။** and then **ဈေးဘယ်လောက်လဲ။** in the same session. If the first search found exactly one product, the workflow can use it for the price question.

## How it works

```mermaid
flowchart TD
    A["POST customer request"] --> B{"Valid session and input type?"}
    B -->|No| E["400 with a Burmese message"]
    B -->|Text| C["Read text_content"]
    B -->|Audio| D["Check file and transcribe speech"]
    C --> F{"Usable text?"}
    D --> F
    F -->|No| E
    F -->|Yes| G["Read last product from PostgreSQL"]
    G --> H["Gemini extracts intents and products"]
    H --> I{"Catalog needed?"}
    I -->|Yes| J["Load catalog, match products and update session"]
    I -->|No| K["Build Burmese reply"]
    J --> K
    K --> L["Request speech and check WAV header"]
    L --> M["Return JSON with text and audio status"]
```

Gemini identifies what the customer is asking. JavaScript handles Burmese numerals, model corrections, follow-ups and reply formatting. Prices, stock counts and warranty periods come from PostgreSQL. The workflow reads the full catalog for each product request and shows up to five matches per search term.

## Set up locally

Import `Myanmar Support Brain - Text and Voice_latest_version.json` into n8n. The export contains the workflow logic. Supply the database, credentials and speech services separately. Local n8n still needs internet access for Gemini. The chain sends the customer message or transcript and previous product to Gemini.

### 1. Prepare PostgreSQL

For a new test database, run the following minimal schema. If you already have these tables, compare the columns and check that `session_id` is unique. The workflow needs read access to both tables and insert and update access to `chat_sessions`.

```sql
CREATE TABLE IF NOT EXISTS public.chat_sessions (
    session_id text PRIMARY KEY,
    last_product text NOT NULL DEFAULT 'NONE',
    updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS public.product_catalog (
    product_name text NOT NULL,
    brand text,
    category text,
    price numeric,
    stock integer,
    warranty_months integer
);
```

Optional sample data for an empty test catalog only. These values are fictional. Store prices in kyat as numbers without currency symbols or commas.

```sql
INSERT INTO public.product_catalog
    (product_name, brand, category, price, stock, warranty_months)
VALUES
    ('iPhone 15', 'Apple', 'Phone', 2500000, 4, 12),
    ('iPhone 16', 'Apple', 'Phone', 3000000, 0, 12),
    ('Samsung TV 55 inch', 'Samsung', 'TV', 1800000, 2, 24);
```

### 2. Connect the nodes

| n8n node | Configuration |
| --- | --- |
| Execute a SQL query-Node1, Node2 and Node3 | Select the same PostgreSQL database for session lookup, session updates and catalog reads. |
| Google Gemini Chat Model | Select a Gemini credential. The export specifies `models/gemini-3.5-flash-lite`. Check availability for your account and select an accessible model if needed. |
| HTTP Request | Speech recognition uses `POST http://myanmar-asr-api:9001/asr`. It sends a multipart file named `audio_file` and expects JSON such as `{"text":"iPhone 15 ရှိလား"}`. |
| Generate Burmese Speech | Speech synthesis uses `POST http://host.docker.internal:9002/tts`. It sends a JSON field named `text` and expects raw WAV bytes. |

Both speech requests have a 60-second timeout. Check the addresses from the n8n runtime. In Docker, the ASR container must be reachable as `myanmar-asr-api` and the TTS host as `host.docker.internal`, or you must update the URLs. You can test text input without ASR.

### 3. Review the store information

Open **Code in JavaScript Node 1** and verify the store name, delivery fees, payment options and other policy replies before using the workflow with customers. Editing the product catalog changes product facts only.

The exported webhook has no authentication configured. Keep it local while testing. Before exposing it publicly, configure access controls, isolate customer sessions and review how execution logs retain messages and recordings. Keep API keys and database passwords in n8n credentials.

## Test with Postman

Use **POST**. The examples assume n8n runs on port 5678. Copy the URL from **Receive Customer Input** if your host or port differs.

| Mode | URL | When to use it |
| --- | --- | --- |
| Test | `http://localhost:5678/webhook-test/mm-support-brain-v5` | Start listening for a test event before each request. |
| Production | `http://localhost:5678/webhook/mm-support-brain-v5` | Use after publishing or activating the workflow. |

### Text and follow-up

Choose **Body → raw → JSON** and send this request.

```json
{
  "session_id": "demo-001",
  "input_type": "text",
  "text_content": "iPhone 15 ရှိလား။"
}
```

With the sample rows, check that the reply reports four units in stock. Send a second request with the same session ID.

```json
{
  "session_id": "demo-001",
  "input_type": "text",
  "text_content": "ဈေးဘယ်လောက်လဲ။"
}
```

The expected price is 2,500,000 kyat. Use a different ID for each conversation. A catalog search saves the term only when one term matches exactly one item without a budget or alternatives request. Other catalog searches write `NONE`. A request that skips the catalog leaves the stored product unchanged.

### Voice recording

Choose **Body → form-data**. Let Postman set the multipart boundary automatically.

| Key | Postman type | Value |
| --- | --- | --- |
| `session_id` | Text | `demo-002` |
| `input_type` | Text | `audio` |
| `audio_binary` | File | Select a recording such as `Iphone15.mp3` |

Attach the actual file. A filename in JSON does not upload audio. The workflow maps the incoming `audio_binary` field to `audio_file` for the ASR service.

## Read the response

Both input types use the same success format. This example shortens the audio for readability.

```json
{
  "reply_text": "iPhone 15 လက်ကျန် 4 လုံး ရှိပါတယ်ရှင်။",
  "audio_base64": "UklGR...",
  "audio_mime_type": "audio/wav",
  "audio_filename": "reply.wav"
}
```

To play the full reply on Windows, save the actual JSON response as `response.json` and run PowerShell in that folder.

```powershell
$reply = Get-Content -Raw -Encoding UTF8 .\response.json | ConvertFrom-Json
if ($reply.audio_base64) {
    $path = Join-Path $PWD 'reply.wav'
    [System.IO.File]::WriteAllBytes($path, [Convert]::FromBase64String($reply.audio_base64))
    Invoke-Item $path
} else {
    $reply.reply_text
    $reply.audio_error
}
```

## Troubleshooting

| HTTP | Code or symptom | What to check |
| --- | --- | --- |
| 400 | `MISSING_SESSION_ID` | Send a nonempty string. The values `default` and `default_session` are reserved. |
| 400 | `INVALID_INPUT_TYPE` | Use lowercase `text` or `audio`. |
| 400 | `EMPTY_TEXT` | Supply a meaningful string in `text_content`. |
| 400 | `INVALID_AUDIO` | Check the file field and recording. Silence, confidence below 0.45 or a no-speech probability of at least 0.8 can trigger rejection. |
| 503 | `ASR_UNAVAILABLE` | Check the ASR address, service logs and multipart field. Try the same question as text. |
| 503 | `SERVICE_UNAVAILABLE` | Inspect the failed execution for SQL, matching or reply-building errors. |
| 200 | `audio_error` is `TTS_UNAVAILABLE` | Display `reply_text`. The three audio fields are null. Verify that TTS returns binary WAV data with a RIFF/WAVE header. |
| 200 | Unexpected product result | Check the extracted terms, then compare the brand, category, model, storage and screen size with the catalog rows. |

