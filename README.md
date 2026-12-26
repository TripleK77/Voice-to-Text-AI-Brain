# Voice-to-Text & AI Brain (Offline n8n)

An offline-first customer support automation workflow built with **n8n**, **freococo myanmar_asr **, **Google Gemini 3.5 flash**, and **PostgreSQL**. It accepts Burmese audio or text inquiries via a REST webhook, identifies the requested product using a local LLM, queries a PostgreSQL product catalog, and returns a formatted Burmese response—all without relying on external cloud AI services.

---

## 🛠️ Tech Stack

* **Orchestration:** n8n (Docker)
* **Speech-to-Text (STT):** Local Faster-Whisper API (`http://whisper:9000/asr`) configured for Burmese (`language=my`)
* **Local LLM:** Google gemini 3.5 flash
* **Database:** PostgreSQL (`public.product_catalog` with 100 sample records)
* **Testing:** Postman

---

## 🔄 How It Works (Start to Finish)

The workflow (`Myanmar Support Brain (Audio/Text)`) processes requests in the following stages:

### 1. Receive Input & Route

* **Receive Customer Input (Webhook):** Listens for `POST` requests at `/webhook/mm-support-brain`. Supports both plain text and `multipart/form-data` audio uploads (`audio_binary`).
* **Is Audio Input (IF Node):** Checks if `input_type` equals `"audio"` to route the request down the Audio branch or the Text branch.

### 2. Input Processing

* **Audio Branch:**
  * **Prepare Audio File (Code Node):** Validates the incoming binary file, detects its extension (`.mp3`, `.wav`, `.ogg`, `.m4a`, `.aac`, `.flac`), and sets the correct MIME type.
  * **HTTP Request (Faster-Whisper):** Sends the audio file to the local Whisper ASR server with Burmese language hints and a product-focused `initial_prompt` (e.g., *LG TV, Samsung, Apple, MSI, Laptop, iPhone, JBL, Speaker, Monitor*).
  * **Use Transcript (Set Node):** Extracts and trims the transcribed text into `user_text`.
* **Text Branch:**
  * **Use Text Content (Set Node):** Maps the incoming `body.text_content` directly to `user_text`.

### 3. Product Identification & Normalization

* **Basic LLM Chain + Google Gemini (`3.5 flash`):** Analyzes `user_text` locally to understand the customer's inquiry and extract the product reference.
* **Search-Term Normalization (Code Node):** Cleans both the original text and the AI output by:
  * Stripping `<think>...</think>` reasoning tags and markdown formatting.
  * Converting Burmese digits (`၀-၉`) to Arabic numerals.
  * Mapping Burmese category terms to English (e.g., `အိုင်ဖုန်း` → `iPhone`, `လက်ပ်တော့` → `Laptop`, `တီဗီ` → `TV`, `စပီကာ` → `Speaker`, `မော်နီတာ` → `Monitor`, `ဖုန်း` → `Phone`).
  * Extracting standardized brand/category or iPhone model names via regex (defaulting to `UNKNOWN` if nothing matches).

### 4. Database Lookup

* **Execute a SQL Query (PostgreSQL):** Runs a parameterized query against `public.product_catalog` using the normalized `search_term`. It ignores spaces/hyphens and matches against `product_name`, `brand + category`, `brand`, or `category` (returning up to 10 matching products as JSON).

### 5. Response Formatting & Delivery

* **Format Burmese Reply (Code Node):** Converts the SQL result into a polite Burmese message containing product name, brand, category, price (ကျပ်), stock count (လုံး), warranty (လ), and availability status (`ပစ္စည်းရှိပါတယ်` / `ပစ္စည်းပြတ်နေပါတယ်`). Handles missing terms or empty results gracefully.
* **Respond to Webhook:** Returns the final JSON payload (`{ "reply_text": "..." }`) with HTTP status `200`.

---

## 🧪 Testing with Postman

Send a `POST` request to your n8n webhook URL: `http://<your-n8n-host>/webhook/mm-support-brain`

* **For Text Input (`JSON`):**

  ```json
  {
    "input_type": "text",
    "text_content": "iPhone 15 Pro ရှိပါသလား"
  }
  ```
* **For Audio Input (`form-data`):**
  * `input_type` (Text): `audio`
  * `audio_binary` (File): Upload a Burmese voice recording (`.mp3`, `.wav`, `.m4a`, etc.)

---

## 🚀 Future Improvements

* Noisy / Fast Audio Test: When provided with a fast-spoken Burmese audio file or an audio file that mixes in English product names, the system must accurately capture the intended meaning.

* RAG Accuracy Test: If a price in Google Sheets is updated and then queried, the system must respond with the new price.

* TTS-Friendly Output Test: The generated text response must not contain any *, #, -, emojis, or abbreviations like "Ks".

* Follow-up Context Test: If the user first asks, "Do you have iPhone 15?" and then sends a follow-up audio file asking, "How much is that?", the system must maintain context and reply with the price of the iPhone 15.

* Gemini Model & Credentials: In Transcribe Myanmar Speech, it is currently set to gemini-3.5-flash-lite; please double-check and change it to gemini-2.5-flash (or a currently valid model). Also, in Gemini Chat Model, please add the model name and connect it using your own API credential instead of Gateway credits.

* System Prompt Placeholders: Please fill in complete sample data for testing in the [Store Name], [Insert delivery fee information], [Insert additional details], and [Insert warranty policy] placeholders. Also, translate the English message in Rule 1 into Burmese.

* Input Validation & Fallback: Please add validation / fallback handling so that the workflow doesn't break if text_content arrives empty or if the Gemini transcript response format is mismatched.

* Memory Session ID: Using 'default_session' when session_id is missing could mix up chats between different customers. Please fix this by returning an error when session_id is missing, or by adding proper handling for it.

* Format Reply Regex: Removing - (hyphens) could break model names like USB-C, so please adjust the regex accordingly.
