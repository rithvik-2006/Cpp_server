

# C++ HTTP Server

## 📖 Overview

This project is a lightweight HTTP server implemented from scratch in **C++17**.
It is designed to handle basic HTTP requests and serve static files with a focus on **simplicity**, **performance**, and **modern C++ best practices**.

---

## ✨ Features

* **HTTP/1.1 Protocol Support** – Handles standard `GET` and `POST` requests.
* **Static File Serving** – Serves files from a configurable root directory.
* **Multi-Client Handling** – Supports multiple simultaneous client connections.
* **Modular Design** – Organized into logical components for easier maintenance and extension.

---

## 🔧 Prerequisites

Ensure you have the following installed:

* A **C++17 compliant compiler** (e.g., GCC 7+, Clang 5+)
* **CMake** (v3.10 or higher)

---

## 🏗️ Building the Project

1. **Clone the repository**:

   ```bash
   git clone https://github.com/YourUsername/YourRepositoryName.git
   cd YourRepositoryName
   ```

2. **Create and enter the build directory**:

   ```bash
   mkdir build && cd build
   ```

3. **Generate build files with CMake**:

   ```bash
   cmake ..
   ```

4. **Compile the project**:

   ```bash
   make
   ```

✅ The `http_server` executable will be created inside the `build` directory.

---

## 🚀 Running the Server

Run the server with:

```bash
./http_server [port_number] [document_root_path]
```

**Example:**

```bash
./http_server 8080 ./web_root
```

This starts the server on **port 8080**, serving files from `./web_root`.

---

## 🌐 Usage

Once running, the server can be accessed via a browser or tools like `curl`.

Example request:

```bash
curl http://localhost:8080/index.html
```

This retrieves `index.html` from the server.

---

## 🤝 Contributing

Contributions are welcome!

* Open an **issue** for bugs or feature suggestions.
* Submit a **pull request** for improvements.

---

## 📜 License

This project is licensed under the **\[License Name]** License – see the `LICENSE.md` file for details.

---

## 🙏 Acknowledgements

* Inspired by open-source C++ networking projects.
* Special thanks to **\[Name/Library]** for inspiration and references.

