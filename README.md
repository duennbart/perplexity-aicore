# perplexity-aicore

## Overview

This repository provides a comprehensive integration framework for leveraging Perplexity AI models through SAP AI Core's Generative AI Hub. Perplexity AI combines advanced language models with real-time web search capabilities, enabling applications to access and synthesize current information from across the internet. This integration allows organizations to harness Perplexity's capabilities within their SAP ecosystem while maintaining enterprise-grade security and governance.

The repository includes Jupyter notebooks demonstrating deployment, standard question-answering workflows, and structured output generation using OpenAI-compatible interfaces.

## Business Use Cases

Perplexity AI's real-time information retrieval and synthesis capabilities make it particularly valuable for business applications requiring current, comprehensive, and factual information. Key enterprise use cases include:

### News and Market Analysis

Monitor and analyze breaking news, market trends, and industry developments in real-time. Organizations can build applications that automatically track relevant news sources, synthesize key insights, and provide decision-makers with timely intelligence. This enables faster response to market changes and competitive movements.

### Geopolitical Risk Assessment

Track geopolitical events, policy changes, and international developments that may impact business operations. Applications can continuously monitor global events, assess potential risks to supply chains, operations, or market conditions, and provide early warning systems for strategic planning.

### Competitive Intelligence

Gather and analyze information about competitors' activities, product launches, strategic moves, and market positioning. Organizations can automate competitive monitoring, identify emerging threats or opportunities, and maintain comprehensive competitive profiles with current information.

### Regulatory Compliance Monitoring

Stay current with evolving regulations, compliance requirements, and legal frameworks across multiple jurisdictions. Applications can track regulatory changes, interpret new requirements, and help organizations maintain compliance by providing timely updates on relevant rules and regulations affecting their industry.

### Due Diligence and Research

Support investment decisions, partnership evaluations, and vendor assessments with comprehensive research capabilities. Applications can gather and synthesize information from multiple sources to support thorough due diligence processes, reducing research time while improving information quality.

## Dependency Management

This repository uses [uv](https://docs.astral.sh/uv/) for environment and dependency management.

1. [Install uv](https://docs.astral.sh/uv/getting-started/installation/)
2. [Sync environment](https://docs.astral.sh/uv/getting-started/features/#projects) with `uv sync`

## Access the Generative AI Hub

To integrate with SAP AI Core's Generative AI Hub, you need to configure authentication through Cloud Foundry service keys. This process establishes secure access to AI Core services and enables your applications to leverage Perplexity AI models.

Follow these steps to set up access:

1. **Login to Cloud Foundry**: Authenticate to your Cloud Foundry environment using Single Sign-On (SSO)

   ```bash
   cf login -a <cf-api-url> -o <your-org> -s <your-space> --sso
   ```

2. **Create a service key**: Generate a service key for your SAP AI Core instance to obtain access credentials

   ```bash
   cf create-service-key <service-instance-name> <service-key-name>
   ```

3. **View the service key**: Retrieve the generated credentials to verify the key was created successfully

   ```bash
   cf service-key <service-instance-name> <service-key-name>
   ```

4. **Export credentials to environment**: Store the service key credentials in a `.env` file for use by the application. This command extracts the credentials and formats them in the VCAP_SERVICES structure expected by the SAP AI SDK

   ```bash
   echo "VCAP_SERVICES='{\"aicore\": [{\"label\": \"aicore\",\"plan\":\"extended\",\"name\":\"aicore-extended\",\"credentials\":$(echo $(cf service-key aicore perplexity-aicore-service-key) | tr -d '\n' | grep -oP '"credentials":\s*\{.*\}' | grep -oP '\{.*\}')]}'" > .env
   ```

The `.env` file will contain the necessary credentials for authenticating with SAP AI Core services in subsequent operations.

## Create a Perplexity Pro Deployment

Before using Perplexity AI models, you need to create a deployment in SAP AI Core. A deployment provisions the model resources and makes them available for inference requests. The deployment process configures the Perplexity Pro model with appropriate resource allocations and exposes an endpoint for your applications to use.

Refer to the notebook for step-by-step instructions on creating and managing deployments:

[create_perplexity_deployment.ipynb](create_perplexity_deployment.ipynb)

## Use Perplexity Through the OpenAI-Compatible Interface

Once deployed, Perplexity models can be accessed through an OpenAI-compatible API interface, allowing you to use familiar OpenAI SDK patterns and tools. This compatibility simplifies integration and enables you to leverage existing OpenAI-based code with minimal modifications.

The repository provides two example notebooks demonstrating different usage patterns:

### Question and Answer Interface

Demonstrates basic question-answering workflows where you can send queries to Perplexity and receive comprehensive, well-researched responses. This interface is ideal for building conversational applications, information retrieval systems, or research assistants.

[perplexity_q_and_a.ipynb](perplexity_q_and_a.ipynb)

### Structured Outputs

Shows how to request and receive responses in structured formats such as JSON. This capability is essential for building applications that need to parse and process model outputs programmatically, enabling integration with downstream systems, data pipelines, or business logic.

[perplexity_structured_outputs.ipynb](perplexity_structured_outputs.ipynb)
