# AI-File-Manager

Here’s a clean draft for your **README.md**:

---

# AI File Manager

**AI File Manager** is an open-source project that enables secure file upload, storage, and retrieval on a self-hosted or cloud-based virtual instance. It combines **user access control (UAC)** with **AI-powered document summarization and semantic search**.

The system ensures that users can manage their files efficiently, collaborate securely, and retrieve documents even if they forget file names or paths.

---

## Features

* **Secure File Uploads**

  * Upload multiple file types: PDF, Word, images, and more.
  * Store files on local disk or AWS S3.

* **User Access Control (UAC)**

  * Manage users and their permissions.
  * Restrict visibility to specific folders and files.

* **AI-Powered Summarization**

  * Each uploaded document is automatically summarized in \~200 characters.
  * Summaries can be reviewed and edited before final submission.
  * Summaries are stored alongside file metadata in a vector database.

* **AI Search (RAG-based)**

  * Forget the filename or path? Use the AI search bar.
  * Retrieve relevant files and locations based on content, not just names.
  * Download or view files directly from results.

---

## Tech Stack

* **Language:** Python
* **Storage:** Local Disk / AWS S3
* **Vector Database:** (planned integrations: Qdrant)
* **Frameworks:** FastAPI / Flask, TBD depending on contributions
* **Authentication & Access Control:** Role-based user management

---

## Installation

```bash
# Clone the repository
git clone https://github.com/mac10046/ai-file-manager.git
cd ai-file-manager

# Create a virtual environment
python -m venv venv
source venv/bin/activate   # On Windows use venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

---

## Usage

1. Start the application:

   ```bash
   python main.py
   ```
2. Access the dashboard in your browser (default: `http://localhost:8099`).
3. Sign in with your user account.
4. Navigate to a folder you have permission for.
5. Upload files, review AI-generated summaries, and save them.
6. Use the AI search bar to find and retrieve files.

---

## Roadmap

* **Upcoming Features**

  * [ ] File sharing functionality.
  * [ ] Knowledgebase mode:

    * Mark files as *knowledgebase entries*.
    * Entire file content stored in the vector database.
    * AI search responds directly with contextual answers from files.
  * [ ] Advanced role-based access control.
  * [ ] UI enhancements for browsing and managing files.

---

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request with your changes.
Make sure your code follows the project’s standards and includes tests where applicable.

---

## License

This project is licensed under the [Creative Commons Zero v1.0 Universal](LICENSE).

---

## Docker Development with DevContainers

To develop in a Docker container with Node.js and Python support:

1. Make sure you have [Docker](https://www.docker.com/get-started) and [VS Code](https://code.visualstudio.com/) installed.
2. Install the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) in VS Code.
3. Open the project folder in VS Code.
4. When prompted, or via the Command Palette, select "Reopen in Container".
5. The container will build and install dependencies from `requirements.txt` (Python) and `package.json` (Node.js).
6. You can now develop with both Node.js and Python in an isolated environment.

Configuration files are located in the `.devcontainer` folder.
