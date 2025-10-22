# Local AI Agent with Docker & Streamlit

A locally deployable AI agent system built with Streamlit and containerized with Docker. This application features a multi-agent research assistant with specialized agents for Computer Science and Biology research, complete with input validation and intelligent routing.

## 🚀 Features

- **Multi-Agent Architecture**: Specialized agents for different research domains
- **Input Guardrails**: Validation to ensure research-focused queries
- **Intelligent Triage**: Automatic routing to appropriate specialist agents
- **Web Interface**: User-friendly Streamlit interface
- **Containerized Deployment**: Docker support for easy deployment
- **Tracing & Monitoring**: Built-in tracing capabilities for debugging and monitoring

## 🏗️ Architecture

The system consists of four main agents:

1. **Guardrail Agent**: Validates if user input is research-related
2. **Triage Agent**: Routes queries to appropriate specialist agents
3. **CS Research Agent**: Handles Computer Science research questions
4. **Biology Research Agent**: Handles Biological research questions

## 📋 Prerequisites

- Docker and Docker Compose installed
- OpenAI API key

## 🚀 Quick Start

### Option 1: Using Docker (Recommended)

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd Local-AI-Agent-with-Docker-streamlit
   ```

2. **Build the Docker image**
   ```bash
   docker build -t local-ai-agent .
   ```

3. **Run the container**
   ```bash
   docker run -p 8080:8080 local-ai-agent
   ```

4. **Access the application**
   Open your browser and navigate to `http://localhost:8080`

### Option 2: Local Development

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd Local-AI-Agent-with-Docker-streamlit
   ```

2. **Install dependencies**
   ```bash
   pip install pydantic-ai openai-agents nest-asyncio streamlit
   ```

3. **Run the application**
   ```bash
   streamlit run app.py --server.port 8080
   ```

## 🔧 Configuration

1. **OpenAI API Key**: Enter your OpenAI API key in the sidebar when prompted
2. **LLM Provider**: Currently supports OpenAI (more providers can be added)

## 💡 Usage

1. Start the application using one of the methods above
2. Enter your OpenAI API key in the sidebar
3. Type your research question in the input field
4. Click "Submit" to get AI-powered research assistance
5. The system will automatically route your question to the most appropriate specialist agent

### Example Questions

- **Computer Science**: "Explain the differences between supervised and unsupervised learning"
- **Biology**: "What are the key stages of mitosis and their significance?"
- **General Research**: "How do neural networks process information?"

## 🛠️ Development

### Project Structure

```
├── app.py          # Main Streamlit application
├── Dockerfile      # Container configuration
└── README.md       # Project documentation
```

### Key Components

- **Agents**: Multi-agent system with specialized research capabilities
- **Guardrails**: Input validation to ensure research-focused queries
- **Tracing**: Built-in monitoring and debugging capabilities
- **Async Support**: Asynchronous processing for better performance

### Adding New Agents

To add a new specialist agent:

1. Create a new `Agent` instance with appropriate instructions
2. Add it to the `handoffs` list of the `triage_agent`
3. Update the triage logic if needed

Example:
```python
physics_research_agent = Agent(
    name="Physics Researcher",
    handoff_description="Specialist agent for Physics Research",
    instructions="You assist with physics research questions and explanations.",
)
```

## 🐳 Docker Details

The application runs in a Python 3.11 slim container:
- **Base Image**: `python:3.11.12-slim-bullseye`
- **Port**: 8080
- **Dependencies**: Automatically installed during build
- **Entry Point**: Streamlit server

## 🔍 Troubleshooting

### Common Issues

1. **Port already in use**: Change the port mapping in the docker run command
   ```bash
   docker run -p 8081:8080 local-ai-agent
   ```

2. **API Key errors**: Ensure your OpenAI API key is valid and has sufficient credits

3. **Container build fails**: Make sure Docker is running and you have internet access for dependency installation

### Logs and Debugging

- Check container logs: `docker logs <container-id>`
- The application includes tracing capabilities for debugging agent interactions

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Built with [Streamlit](https://streamlit.io/) for the web interface
- Powered by [OpenAI Agents](https://github.com/openai/openai-agents) for AI capabilities
- Uses [Pydantic AI](https://ai.pydantic.dev/) for structured agent interactions

## 📞 Support

If you encounter any issues or have questions:
1. Check the [Issues](../../issues) section
2. Create a new issue with detailed information about your problem
3. Include relevant logs and system information

---

**Made with ❤️ for the AI research community**