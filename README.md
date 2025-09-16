# 007-Agent: AI-Powered Code Review Agent

An intelligent code review agent powered by Google's Gemini AI that automatically analyzes code changes and provides detailed feedback, suggestions, and improvements. This agent can review code changes in any directory and provide professional-grade code review comments.

## 🚀 Project Overview

The 007-Agent is designed to automate and enhance the code review process by:

- **Automated Code Analysis**: Uses Git to detect file changes and analyze diffs
- **AI-Powered Reviews**: Leverages Google's Gemini 2.5 Flash model for intelligent code analysis
- **Professional Feedback**: Provides structured, actionable feedback following industry best practices
- **Tool Integration**: Includes custom tools for file change detection and analysis
- **Streaming Output**: Real-time streaming of review results for better user experience

## 🛠️ Tools & Technologies Used

### Core Technologies
- **[Bun](https://bun.com)** - Fast JavaScript runtime and package manager
- **[TypeScript](https://www.typescriptlang.org/)** - Type-safe JavaScript development
- **[AI SDK](https://sdk.vercel.ai/)** - Vercel's AI SDK for LLM integration
- **[Google Gemini](https://ai.google.dev/)** - Google's advanced AI model (Gemini 2.5 Flash)

### Key Dependencies
- `@ai-sdk/google` - Google AI integration
- `ai` - Core AI SDK functionality
- `simple-git` - Git operations and diff analysis
- `zod` - Runtime type validation

### Features
- **Git Integration**: Automatically detects and analyzes code changes
- **Streaming Responses**: Real-time output for better user experience
- **Custom Tools**: Extensible tool system for code analysis
- **Professional Prompts**: Expert-level code review system prompts
- **Type Safety**: Full TypeScript support with runtime validation

## 📋 Prerequisites

Before running this project, ensure you have:

1. **Bun Runtime**: Install [Bun](https://bun.com) (v1.2.22 or later)
2. **Google AI API Key**: Get your API key from [Google AI Studio](https://aistudio.google.com/)
3. **Git Repository**: The project should be run in a Git repository with changes to review

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/raysummer9/007-Agent.git
cd 007-Agent
```

### 2. Install Dependencies
```bash
bun install
```

### 3. Set Up Environment Variables
Create a `.env` file in the project root:
```bash
GOOGLE_GENERATIVE_AI_API_KEY=your_api_key_here
```

### 4. Verify Installation
```bash
bun run index.ts
```

## 🎯 Usage

### Basic Usage
Run the agent to review code changes in the current directory:
```bash
bun run index.ts
```

### Reviewing Another Project
To review code changes in a different project directory, modify the prompt in `index.ts`:

```typescript
await codeReviewAgent(
  "Review the code changes in '/path/to/your/project' directory, make your reviews and suggestions file by file"
);
```

### Custom Review Prompts
You can customize the review focus by modifying the prompt:

```typescript
// Focus on security issues
await codeReviewAgent(
  "Review the code changes in '../my-project' directory with a focus on security vulnerabilities and best practices"
);

// Focus on performance
await codeReviewAgent(
  "Review the code changes in '../my-project' directory with emphasis on performance optimization and efficiency"
);

// General comprehensive review
await codeReviewAgent(
  "Review the code changes in '../my-project' directory, provide comprehensive feedback on code quality, maintainability, and best practices"
);
```

## 📁 Project Structure

```
007-Agent/
├── index.ts          # Main application entry point
├── tools.ts          # Custom tools for Git operations
├── prompts.ts        # AI system prompts for code review
├── package.json      # Project dependencies and configuration
├── tsconfig.json     # TypeScript configuration
├── .gitignore        # Git ignore rules
└── README.md         # Project documentation
```

## 🔧 Configuration

### Customizing the AI Model
To use a different Gemini model, modify the model in `index.ts`:
```typescript
model: google("models/gemini-2.5-flash"), // or other available models
```

### Adjusting Review Parameters
- **Step Count**: Modify `stepCountIs(10)` to limit the number of review steps
- **Excluded Files**: Update the `excludeFiles` array in `tools.ts` to exclude specific files from review

### Custom System Prompts
Edit `prompts.ts` to customize the AI's review behavior and focus areas.

## 🚀 Running on Another Project

### Method 1: Direct Path Modification
1. Open `index.ts`
2. Change the directory path in the prompt:
   ```typescript
   await codeReviewAgent(
     "Review the code changes in '/absolute/path/to/your/project' directory, make your reviews and suggestions file by file"
   );
   ```

### Method 2: Command Line Arguments (Future Enhancement)
You can extend the project to accept command line arguments:
```bash
bun run index.ts --path /path/to/project
```

### Method 3: Environment Variable
Set the project path via environment variable:
```bash
export PROJECT_PATH="/path/to/your/project"
bun run index.ts
```

## 🎨 Features & Capabilities

### Code Review Focus Areas
The agent reviews code across multiple dimensions:

1. **Correctness** - Logic errors, bugs, and edge cases
2. **Clarity** - Code readability and documentation
3. **Maintainability** - Code structure and organization
4. **Consistency** - Adherence to coding standards
5. **Performance** - Efficiency and optimization opportunities
6. **Security** - Vulnerabilities and security best practices
7. **Testing** - Test coverage and quality
8. **Scalability** - Architecture and design patterns

### Output Format
The agent provides:
- **File-by-file analysis** of changed code
- **Specific line references** for issues
- **Actionable suggestions** for improvements
- **Best practice recommendations**
- **Security and performance insights**

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes and commit: `git commit -m 'Add feature'`
4. Push to the branch: `git push origin feature-name`
5. Submit a pull request

## 📄 License

This project is private and proprietary.

## 🆘 Troubleshooting

### Common Issues

**API Key Not Found**
- Ensure your Google AI API key is set in the environment variables
- Check that the `.env` file is in the project root

**Git Repository Not Found**
- Ensure you're running the agent in a Git repository
- Verify the target directory path is correct

**No Changes Detected**
- Make sure there are uncommitted changes in the target directory
- Check that files aren't excluded in the `excludeFiles` array

### Getting Help
- Check the [Google AI SDK documentation](https://sdk.vercel.ai/)
- Review the [Bun documentation](https://bun.com/docs)
- Open an issue in this repository

---

Built with ❤️ using Bun, TypeScript, and Google Gemini AI
