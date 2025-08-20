# CrewAI Gemini Blog Generator

A CrewAI-powered blog post generator that uses Google's Gemini API to research, write, and edit high-quality blog content automatically.

## Clone the Repository

\`\`\`bash
git clone https://github.com/your-username/crewai-gemini-blog-generator.git
cd crewai-gemini-blog-generator
\`\`\`

## Set Up a Virtual Environment

\`\`\`bash
python -m venv venv
source venv/bin/activate  # On Windows: .\\venv\\Scripts\\activate
\`\`\`

## Install Dependencies

\`\`\`bash
pip install crewai==0.28.8 crewai_tools==0.1.6 langchain_community==0.0.29 langchain-google-genai python-dotenv
\`\`\`

## Configure the Gemini API Key

1. Obtain your API key from [Google AI Studio](https://aistudio.google.com/).
2. Create a \`.env\` file in the project root:

\`\`\`env
GOOGLE_API_KEY=your-actual-gemini-api-key
\`\`\`

> 🔐 **Security Note**: Never commit your \`.env\` file or API key to version control.

## Usage

### Run the Script

\`\`\`bash
python Agent.py
\`\`\`

Output is saved to \`output.md\`.

### Customize the Topic

Edit the topic in \`Agent.py\`:

\`\`\`python
result = retry_with_backoff(lambda: crew.kickoff(inputs={"topic": "Your New Topic"}))
\`\`\`

## License

MIT License
EOF