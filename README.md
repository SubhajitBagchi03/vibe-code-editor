# ⚡ VibeCode IDE: Next-Gen AI Web Editor

VibeCode IDE is a browser-native development environment designed for modern full-stack workflows. Built with **Next.js 15** and **WebContainers**, it allows developers to boot up full Node.js environments and execute code in real-time without leaving the browser. 

Featuring local AI integration via **Ollama**, VibeCode provides smart completions and an intelligent chat assistant for a seamless coding experience.

---

## 🔥 Key Functionalities

* **In-Browser Runtime:** Leverages **WebContainers** to run frontend and backend services directly in the browser tab.
* **Local AI Engine:** Uses **Ollama (CodeLlama/DeepSeek)** for privacy-focused code suggestions and chat-based refactoring.
* **Professional Editor:** Powered by **Monaco Editor** with full syntax support, auto-formatting, and custom keybindings.
* **Dynamic Scaffolding:** Instant setup for React, Next.js, Vue, Angular, and Hono templates.
* **Integrated Shell:** Full terminal simulation using **xterm.js** for package management and script execution.
* **Secure Authentication:** User management via **NextAuth** supporting GitHub and Google OAuth.

---

##  Tech Stack

| Layer         | Technology                                   |
|---------------|----------------------------------------------|
| Framework     | Next.js 15 (App Router)                      |
| Styling       | TailwindCSS, ShadCN UI                       |
| Language      | TypeScript                                   |
| Auth          | NextAuth (Google + GitHub OAuth)             |
| Editor        | Monaco Editor                                |
| AI Suggestion | Ollama (LLMs running locally via Docker)     |
| Runtime       | WebContainers                                |
| Terminal      | xterm.js                                     |
| Database      | MongoDB (via DATABASE_URL)                   |

---



