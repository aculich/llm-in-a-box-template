# LLM-in-a-Box: Researcher Guide

**Practical Guide for Researchers and PhD Students**

## Quick Start Overview

LLM-in-a-Box provides you with a unified interface to access multiple AI models—both commercial (GPT-4, Claude, Gemini) and self-hosted (Llama, Gemma, etc.)—through a single chat interface and API. This guide focuses on how to use it effectively in your research workflows.

### Getting Access

1. **Check with your IT department**: Many institutions deploy LLM-in-a-Box centrally
2. **Self-deployment**: If deploying yourself, see the [Quick Start Guide](QUICKSTART.md)
3. **Access URLs**: Typically available at:
   - Chat interface: `http://chat.yourdomain.edu` or `http://chat.project.docker` (local)
   - Model router UI: `http://llm.yourdomain.edu/ui` (for administrators)

## What Problems Does This Solve for Research?

### 1. Privacy-Sensitive Research

**Problem**: You have data that cannot be sent to commercial AI services (patient records, confidential surveys, proprietary data).

**Solution**: LLM-in-a-Box runs on your institution's infrastructure. Your data never leaves your control.

**Example**: A medical researcher analyzing patient notes can upload documents, ask questions, and generate summaries without violating HIPAA regulations.

### 2. Reproducible Research

**Problem**: Commercial AI services change their models frequently, making it impossible to reproduce results from last month's experiments.

**Solution**: With self-hosted models, you can use the exact same model version consistently.

**Example**: A computational linguist can document "Used Llama 3.2 1B-Instruct (commit abc123) on 2025-01-15" and others can reproduce the exact same results.

### 3. Cost Management

**Problem**: Heavy API usage for research can become expensive quickly.

**Solution**: Use self-hosted models for routine tasks, commercial models only when needed.

**Example**: A researcher can use a local Llama model for 90% of tasks (free) and only call GPT-4 for specialized analysis (costs money).

### 4. Model Comparison

**Problem**: Different models excel at different tasks, but switching between services is cumbersome.

**Solution**: Access all models through one interface, compare outputs easily.

**Example**: Test the same question on GPT-4, Claude, and Llama side-by-side to see which performs best for your specific task.

## Key Use Cases

### Use Case 1: Literature Review Assistant

**Scenario**: You have 50 research papers to review for your literature review chapter.

**How LLM-in-a-Box Helps**:

1. **Upload Papers**: Use the document upload feature in the chat interface
2. **Ask Questions**: "What are the main findings across these papers about X?"
3. **Generate Summaries**: "Create a summary table comparing methodologies used in these studies"
4. **Extract Information**: "List all datasets mentioned in these papers"

**RAG Capabilities**: With document extraction (Docling) enabled, the system can:
- Process PDFs, Word documents, and other formats
- Extract structured information
- Answer questions based on document content
- Maintain references to source documents

**Example Workflow**:
```
You: "I've uploaded 20 papers on climate modeling. What are the three most common 
      limitations mentioned across these papers?"

AI: [Analyzes all uploaded papers]
    "Based on the 20 papers you've uploaded, the three most common limitations are:
    1. Computational resource constraints (mentioned in 18 papers)
    2. Data quality and availability issues (mentioned in 15 papers)
    3. Model validation challenges (mentioned in 12 papers)
    
    Would you like me to provide specific examples from the papers?"
```

### Use Case 2: Code Generation and Debugging

**Scenario**: You're writing data analysis scripts in Python/R and need help with implementation.

**How LLM-in-a-Box Helps**:

1. **Code Generation**: "Write a Python function to perform X analysis on Y data format"
2. **Debugging**: Paste error messages and get explanations and fixes
3. **Documentation**: "Explain what this code does" or "Add comments to this function"
4. **Optimization**: "How can I make this code run faster?"

**Advantages Over Public Services**:
- Your code never leaves your infrastructure
- Can work with proprietary codebases
- No rate limits for local models
- Can use multiple models to compare code suggestions

**Example Workflow**:
```
You: "I have a pandas DataFrame with columns A, B, C. I need to group by A, 
      calculate the mean of B, and filter where the mean is greater than 10. 
      Write the code."

AI: [Generates code]
    ```python
    result = df.groupby('A')['B'].mean()
    filtered = result[result > 10]
    ```

You: "Actually, I need to also include column C in the grouping."

AI: [Modifies code]
    ```python
    result = df.groupby(['A', 'C'])['B'].mean()
    filtered = result[result > 10]
    ```
```

### Use Case 3: Data Analysis Assistant

**Scenario**: You have a dataset and need help with analysis approaches, statistical methods, or interpretation.

**How LLM-in-a-Box Helps**:

1. **Method Selection**: "What statistical test should I use for this type of data?"
2. **Interpretation**: "Help me interpret these regression results"
3. **Visualization**: "Suggest visualizations for this dataset"
4. **Documentation**: "Write a methods section describing this analysis"

**Privacy Benefits**:
- Discuss sensitive data without sending it to external services
- Get help with proprietary datasets
- Maintain data confidentiality

### Use Case 4: Writing and Editing Support

**Scenario**: You're writing a research paper and need help with structure, clarity, or language.

**How LLM-in-a-Box Helps**:

1. **Structure**: "Help me organize this section"
2. **Clarity**: "Rewrite this paragraph to be clearer"
3. **Language**: "Improve the grammar and style of this paragraph"
4. **Summaries**: "Create a 200-word abstract from this introduction"

**Important Note**: Always review and verify AI-generated content. Use AI as a writing assistant, not as a replacement for your own critical thinking and expertise.

### Use Case 5: Custom Research Assistants (RAG)

**Scenario**: You want to create an AI assistant that knows about your specific research domain, your lab's previous work, or institutional knowledge.

**How LLM-in-a-Box Helps**:

1. **Upload Domain Knowledge**: Upload papers, documentation, datasets
2. **Create Knowledge Base**: System processes and indexes your documents
3. **Query Your Knowledge**: Ask questions that draw from your uploaded content
4. **Maintain Context**: System remembers your documents across conversations

**Example**: A research group studying urban planning could:
- Upload all their previous papers
- Upload relevant city planning documents
- Upload datasets and their documentation
- Create an assistant that answers questions based on this specific knowledge

## Integration with Research Tools

### Programmatic Access (API)

LLM-in-a-Box provides an OpenAI-compatible API, meaning you can use it from any programming language or tool that supports OpenAI's API format.

**Python Example**:
```python
import openai

# Point to your LLM-in-a-Box instance
client = openai.OpenAI(
    base_url="http://llmrouter:4000/v1",
    api_key="your-api-key-here"
)

# Use it like OpenAI's API
response = client.chat.completions.create(
    model="gpt-4o",  # or "claude-sonnet-4" or "gemma2:2b"
    messages=[
        {"role": "user", "content": "Analyze this data..."}
    ]
)
```

**R Example** (using httr):
```r
library(httr)

response <- POST(
  url = "http://llmrouter:4000/v1/chat/completions",
  add_headers(
    "Authorization" = "Bearer your-api-key-here",
    "Content-Type" = "application/json"
  ),
  body = list(
    model = "gpt-4o",
    messages = list(
      list(role = "user", content = "Your question here")
    )
  ),
  encode = "json"
)
```

### Jupyter Notebooks

You can integrate LLM-in-a-Box directly into Jupyter notebooks for interactive analysis:

```python
# In a Jupyter notebook
from openai import OpenAI

client = OpenAI(
    base_url="http://llmrouter:4000/v1",
    api_key="your-key"
)

# Use in data analysis workflow
def explain_statistical_test(data):
    prompt = f"I have this data: {data.describe()}. What statistical test should I use?"
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message.content
```

### Command-Line Tools

You can create simple command-line wrappers:

```bash
#!/bin/bash
# llm-ask.sh - Simple CLI wrapper

curl -X POST http://llmrouter:4000/v1/chat/completions \
  -H "Authorization: Bearer $LLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{
    \"model\": \"gpt-4o\",
    \"messages\": [{\"role\": \"user\", \"content\": \"$1\"}]
  }" | jq -r '.choices[0].message.content'
```

Usage: `./llm-ask.sh "What is machine learning?"`

## Best Practices

### 1. Model Selection

**When to use commercial models (GPT-4, Claude)**:
- Complex reasoning tasks
- Tasks requiring latest knowledge
- When you need the highest quality output
- One-off analyses where cost is acceptable

**When to use self-hosted models (Llama, Gemma)**:
- Routine tasks and iterations
- When you need consistent, reproducible results
- High-volume operations
- When working with sensitive data (even if model is less capable)

**When to use both**:
- Generate initial draft with commercial model, refine with local model
- Compare outputs from multiple models
- Use local model for routine tasks, commercial for critical analyses

### 2. Privacy and Data Handling

- **Sensitive Data**: Always use self-hosted models for sensitive data
- **Public Data**: Commercial models are fine for public information
- **Data Retention**: Be aware of your institution's data retention policies
- **Export**: Download important conversations for your records

### 3. Reproducibility

- **Document Model Versions**: Note which model and version you used
- **Save Prompts**: Keep records of prompts that produced important results
- **Version Control**: Consider version-controlling your prompts and workflows
- **Reproducibility Tests**: Re-run important analyses periodically to ensure consistency

### 4. Cost Management

- **Start with Local Models**: Try self-hosted models first
- **Use Commercial Selectively**: Reserve commercial models for tasks that truly need them
- **Batch Operations**: Group related requests to reduce API calls
- **Monitor Usage**: Check usage statistics in the model router UI

## Troubleshooting Common Issues

### Models Not Appearing

**Problem**: You don't see the model you want in the chat interface.

**Solutions**:
1. Check with your administrator - models need to be registered in the router
2. Verify you have access to the model (some may be restricted)
3. Check the model router UI to see available models

### Slow Responses

**Problem**: Responses are taking a long time.

**Possible Causes**:
- Using a large local model on CPU (try a smaller model or GPU)
- Network latency to commercial APIs
- High system load

**Solutions**:
- Try a smaller/faster model
- Use commercial APIs for faster responses (if acceptable)
- Check system resources

### API Errors

**Problem**: Getting errors when using the API programmatically.

**Common Issues**:
- Incorrect API endpoint URL
- Missing or invalid API key
- Model name mismatch

**Solutions**:
- Verify the base URL (should be `http://llmrouter:4000/v1` or your domain)
- Check your API key in the model router UI
- Verify model names match exactly (case-sensitive)

## Getting Help

1. **Documentation**: Check the [Quick Start Guide](QUICKSTART.md) and [Public Understanding](PUBLIC_UNDERSTANDING.md)
2. **IT Support**: Contact your institution's Research IT team
3. **Community**: Check the project's GitHub repository for issues and discussions
4. **Administrators**: For technical issues, see the [IT Admin Guide](IT_ADMIN_GUIDE.md)

## Advanced Features

### Custom RAG Systems

With document extraction enabled, you can build sophisticated RAG systems:

1. **Upload Documents**: Papers, documentation, datasets
2. **System Processing**: Docling extracts and structures content
3. **Vector Storage**: Qdrant stores embeddings for semantic search
4. **Query**: Ask questions that draw from your documents

### Model Fine-Tuning

For advanced users, you can fine-tune models on your specific domain:

1. Prepare training data
2. Use fine-tuning tools (separate from LLM-in-a-Box)
3. Deploy fine-tuned model via Ollama
4. Access through LLM-in-a-Box interface

### Workflow Automation

Integrate LLM-in-a-Box into automated research workflows:

- Data processing pipelines
- Automated report generation
- Quality checks and validation
- Literature monitoring and summarization

## Next Steps

1. **Try the Chat Interface**: Start with simple questions to get familiar
2. **Upload Documents**: Experiment with RAG capabilities
3. **Try API Access**: Integrate into your research scripts
4. **Explore Models**: Test different models to see which work best for your tasks
5. **Build Workflows**: Create custom tools that leverage AI capabilities

## Related Resources

- [Public Understanding Guide](PUBLIC_UNDERSTANDING.md) - Overview of what LLM-in-a-Box is
- [Executive Summary](EXECUTIVE_SUMMARY.md) - Strategic overview for leadership
- [IT Admin Guide](IT_ADMIN_GUIDE.md) - Technical details for administrators
- [Quick Start Guide](QUICKSTART.md) - Setup and deployment instructions
- [Quick Reference](QUICK_REFERENCE.md) - Common commands and configurations
- [Architecture Diagrams](diagrams/) - Visual understanding of the system
- [Glossary](GLOSSARY.md) - Definitions of technical terms

