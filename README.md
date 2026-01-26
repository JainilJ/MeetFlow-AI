# MeetFlow AI


MeetFlow AI is a comprehensive platform designed to transcribe, summarize, and extract actionable insights from your meetings. By uploading audio recordings, pre-existing transcripts, or sending a bot to join live calls, you can transform lengthy discussions into concise summaries and structured tasks, seamlessly integrating with your existing workflows.

## Features

-   **Multi-Modal Input**: Process meetings from audio files (MP3, WAV, M4A), transcript files (TXT, JSON, SRT), or by sending an AI bot to join live Zoom, Google Meet, or MS Teams calls.
-   **AI-Powered Transcription & Diarization**: Utilizes the WhisperX model to generate highly accurate, time-stamped transcripts with speaker identification (diarization).
-   **Insight Extraction**: Leverages the Llama-3.3-70b model via the Groq API to automatically generate concise executive summaries, key decisions, and a structured list of action items.
-   **Interactive Task Management**: Review, edit, and confirm AI-generated tasks directly in the web interface. Adjust assignees, priorities, and due dates before pushing to other services.
-   **Workflow Integration**: Confirmed tasks can trigger external workflows via n8n webhooks, enabling seamless integration with tools like Jira, Slack, and Google Calendar.
-   **Team Member Mapping**: Configure mappings between names extracted by the AI and specific user accounts in services like Jira and Slack to ensure correct task assignment.

## Architecture

MeetFlow AI is a full-stack application with a modular architecture consisting of a frontend, a backend API, and an external AI processing service for transcription.

1.  **Frontend (React + Vite)**: A modern, responsive user interface for uploading files, managing the meeting bot, viewing transcripts, and interacting with AI-generated summaries and tasks.
2.  **Backend (Node.js + Express)**: A central API that handles file uploads, manages meeting records in MongoDB, and orchestrates the analysis pipeline.
    -   **Bot Service Proxy**: Includes a Python/Flask sidecar service that integrates with the `attendee.dev` API to manage the live meeting bot. The Node.js backend acts as a proxy to this service.
    -   **Services**: Contains dedicated services for transcription (via Gradio), content chunking, and insight extraction (via LangChain/Groq).
3.  **AI Transcription Service (Gradio + WhisperX)**: The transcription and diarization logic is hosted as a Gradio web service, typically run on a GPU-accelerated environment like Google Colab. The backend sends audio files to this service and receives a structured transcript in return.

## Tech Stack

| Component               | Technology                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Frontend**            | React, Vite, Tailwind CSS, Framer Motion, React Router                                                       |
| **Backend**             | Node.js, Express.js, Mongoose, Python, Flask                                                                 |
| **Database**            | MongoDB                                                                                                      |
| **Job Queue**           | In-memory queue for task processing                                                                          |
| **Transcription & AI**  | WhisperX (large-v3), Pyannote Audio, Gradio, LangChain, Groq API (Llama-3.3-70b)                             |
| **Live Meeting Bot**    | Attendee.dev API                                                                                             |

## Getting Started

To run MeetFlow AI locally, you will need to set up the frontend, backend, and the external transcription service.

### Prerequisites

-   Node.js (v20+)
-   npm or yarn
-   Python 3.9+ and `pip`
-   MongoDB instance
-   A Git client

### 1. Transcription Service (Gradio + WhisperX)

The transcription service runs independently. The easiest way to set this up is using the provided Jupyter Notebook on a GPU-enabled platform like Google Colab.

1.  Open the `audiotranscript.ipynb` notebook in Google Colab.
2.  Add your Hugging Face token to the `HF_TOKEN` variable in the notebook.
3.  Run all cells. The final cell will start a Gradio server and provide a public URL (e.g., `https://xxxxx.gradio.live`).
4.  Copy this public URL. You will need it for the backend configuration.

### 2. Backend Setup

1.  Clone the repository:
    ```bash
    git clone https://github.com/JainilJ/MeetFlow-AI.git
    cd MeetFlow-AI/backend
    ```
2.  Install Node.js dependencies:
    ```bash
    npm install
    ```
3.  Install Python dependencies for the bot service:
    ```bash
    pip install -r requirements.txt
    ```
4.  Create a `.env` file from the example:
    ```bash
    cp .env.example .env
    ```
5.  Edit the `.env` file and add your configuration:
    ```
    # Server
    PORT=3001
    NODE_ENV=development

    # MongoDB
    MONGODB_URI=mongodb://localhost:27017/meetflow

    # Frontend URL (CORS)
    FRONTEND_URL=http://localhost:5173

    # Gradio Diarization Endpoint (from Step 1)
    GRADIO_ENDPOINT=https://your-colab-url.gradio.live

    # LLM Provider (Groq API Key)
    LLM_PROVIDER=groq
    LLM_API_KEY=gsk_YourGroqApiKey
    LLM_MODEL=llama-3.3-70b-versatile
    ```
6.  Start the backend server:
    ```bash
    npm run dev
    ```
    This command will start the Node.js server and automatically spawn the Python bot service on port 5001.

### 3. Frontend Setup

1.  In a new terminal, navigate to the frontend directory:
    ```bash
    cd ../frontend
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Start the frontend development server:
    ```bash
    npm run dev
    ```
4.  Open your browser and navigate to `http://localhost:5173`. The application should now be running.

## Usage

1.  **Upload a File**: On the main page, select either "Audio Recording" or "Transcript". Drag and drop your file or click to browse.
2.  **Use the Meeting Bot**: Select "Join Meeting Bot", paste the URL of your Zoom or Google Meet call, and click "Join Meeting Now".
3.  **Monitor Progress**: After initiating a job, you will be redirected to a processing page that shows the real-time status of the analysis pipeline.
4.  **View Results**: Once processing is complete, you will be taken to the transcript page. From there, you can navigate to the "Summary & Tasks" view.
5.  **Manage Tasks**: On the summary page, review the AI-generated action items. You can edit the assignee, priority, due date, and action type for each task.
6.  **Confirm Tasks**: Click "Confirm" on individual tasks or "Confirm Tasks" at the bottom to send the enriched task data to your configured n8n webhook for further automation.
7.  **Manage Team**: Navigate to the "Team" page to add or edit team members, mapping their names to service-specific identifiers (like Jira email or Slack User ID) to improve task assignment accuracy.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
