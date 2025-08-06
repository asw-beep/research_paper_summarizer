# research_paper_summarizer
Type in a Research topic and get hold of 5 research papers and their summary  from Arxiv

🔬 Research Paper Finder & Summarizer

An AI-powered tool that fetches the latest research papers from arXiv on any topic and uses Google's Gemini to provide concise summaries. The backend logic is orchestrated with a powerful n8n workflow, and the user interface is built with Gradio.

<img width="1740" height="817" alt="image" src="https://github.com/user-attachments/assets/bd8ec588-0959-498d-aee1-49ede6d3e126" />


<img width="1436" height="440" alt="image" src="https://github.com/user-attachments/assets/eaf3c9a1-c254-4de1-b372-7381d8808be7" />



✨ Features

    Topic-based Search: Enter any research topic to find relevant papers.

    Real-time Fetching: Pulls the most recent publications directly from the arXiv API.

    AI-Powered Summaries: Leverages the Google Gemini Pro model to generate high-quality, concise summaries of up to five papers per search.

    Simple Web UI: A clean, user-friendly interface powered by Gradio.

    No-Code/Low-Code Backend: The entire backend data processing pipeline is built and visualized in n8n.

⚙️ How It Works: The Architecture

The project is split into a frontend UI and a backend workflow that communicate via a webhook.

    Frontend (Gradio): A user enters a research topic into the Gradio interface and clicks "Submit".

    Webhook Trigger: The Gradio app sends the topic to a predefined n8n webhook URL.

    Backend (n8n Workflow): The n8n workflow is triggered and executes the following steps:

        Webhook: Catches the incoming POST request with the research topic.

        HTTP Request: Queries the arXiv API using the topic (http://export.arxiv.org/api/query?search_query=...).

        XML to JSON: Converts the XML response from arXiv into a structured JSON format.

        Split Out: Isolates the first 5 papers from the results for processing.

        Message a Model (Gemini): For each paper, it sends the abstract and title to the Gemini Pro model with a prompt to summarize it.

        Edit Fields: Structures the final data (title, summary, PDF link) into a clean format.

    Display Results: The final JSON data is sent back to the Gradio app, which then displays the formatted results to the user.

(The n8n workflow visualizes the entire backend process from receiving the webhook to summarizing with Gemini.)

🛠️ Tech Stack

    Backend Workflow: n8n

    Frontend UI: Gradio

    Language Model: Google Gemini API

    Data Source: arXiv API

    Programming Language: Python

