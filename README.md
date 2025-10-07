
# 🚀 Gemini AI Flask Server

A simple Flask-based server that uses **Google Gemini AI** models to generate, debug, and complete code. The server supports multiple endpoints for code completion, debugging, and custom prompts. Models automatically fallback in priority order if one fails.

**Deployed URL:** [https://project-g-1.vercel.app/](https://project-g-1.vercel.app/)

---

## ⚙️ Setup

1. Make sure you have your **GEMINI_API** key set in environment variables.
2. Install required packages:

```bash
pip install flask flask-cors google-generativeai
```

3. Run the server locally:

```bash
python app.py
```

The server runs on `http://127.0.0.1:5000` by default.

---

## 📌 Endpoints

### 1. Home

- **URL:** `/`
- **Method:** `GET`
- **Description:** Check if the server is running.
- **Response:**

```json
{
  "message": "🚀 Server running successfully!"
}
```

---

### 2. Todo Code Completion

- **URL:** `/todo`
- **Method:** `POST`
- **Body:** Raw code text.
- **Description:** Detects programming language and completes `TODO` comments in your code.
- **Request Example (Postman/Thunder Client):**

```
POST https://project-g-1.vercel.app/todo
Body: raw
Type: Text
Content:
print("Hello")
# TODO: add user input
```

- **Response Example:**

```json
{
  "todo_suggestion": "print('Hello')\nuser_input = input('Enter value: ')",
  "model_used": "gemini-2.5-pro"
}
```

- **Error Response (if body is empty):**

```json
{
  "error": "❌ Please provide code in raw body"
}
```

---

### 3. Debug Code

- **URL:** `/debug`
- **Method:** `POST`
- **Body:** Raw code text.
- **Description:** Detects errors in your code and provides a corrected version.
- **Request Example:**

```
POST https://project-g-1.vercel.app/debug
Body: raw
Type: Text
Content:
prnt("Hello World")
```

- **Response Example:**

```json
{
  "debug_suggestion": "print('Hello World')",
  "model_used": "gemini-2.5-flash"
}
```

- **Error Response:**

```json
{
  "error": "❌ Please provide code in raw body"
}
```

---

### 4. Custom Prompt

- **URL:** `/prompt`
- **Method:** `POST`
- **Body:** Raw text query.
- **Description:** Generate AI responses for any custom text prompt.
- **Request Example:**

```
POST https://project-g-1.vercel.app/prompt
Body: raw
Type: Text
Content:
Explain the Python GIL in simple terms.
```

- **Response Example:**

```json
{
  "response": "The Python Global Interpreter Lock (GIL) ensures that only one thread executes Python bytecode at a time...",
  "model_used": "gemini-1.5-pro"
}
```

- **Error Response:**

```json
{
  "error": "❌ Please provide prompt text in raw body"
}
```

---

## ⚡ Model Fallback

The server tries the following models in priority order until one succeeds:

```
gemini-2.5-pro
gemini-2.5-flash
gemini-1.5-pro
gemini-1.5-flash
gemini-pro
```

---

## 💡 Usage Notes

1. Always use **POST** with **raw text body** for `/todo`, `/debug`, and `/prompt`.
2. The server automatically handles fallback between Gemini models.
3. Ensure your **GEMINI_API** key is valid and has access to the deployed models.
4. If all models fail, the server returns:

```json
{
  "response": "❌ All models failed. Please try again later.",
  "model_used": null
}
```

---

## 🛠️ Example Workflow (Thunder Client / Postman)

1. Select **POST**.
2. Enter endpoint URL (`/todo`, `/debug`, `/prompt`).
3. Go to **Body → raw → Text**.
4. Paste your code or prompt.
5. Send request.
6. Read AI-generated response in the JSON output.

---

**Enjoy your Gemini AI Flask Server!** 🚀
