# Market Research Crew

A multi-agent AI system built with CrewAI that conducts comprehensive market research for new product ideas. 

## Overview

This project uses a collaborative group of AI agents to analyze product ideas, understand market dynamics, gather competitive intelligence, research customer insights, and provide a business strategy. The agents work sequentially to produce a final, detailed market research report.

## Agents

The crew consists of the following specialized agents:
- Market Research Specialist: Gathers initial market data and trends.
- Competitive Intelligence Analyst: Analyzes competitors and their strategies.
- Customer Insights Researcher: Identifies target audience needs and pain points.
- Product Strategy Advisor: Formulates product positioning and feature strategies.
- Business Analyst: Synthesizes all findings into a comprehensive business report.

## Tools Used

The agents utilize the following tools to gather live data from the web:
- SerperDevTool: For Google search queries.
- ScrapeWebsiteTool: For extracting content from websites.
- SeleniumScrapingTool: For scraping dynamic web pages.

## Setup and Installation

1. Ensure Python 3.10+ is installed on your system.
2. Install project dependencies:
   ```bash
   crewai install
   ```
3. Set up your environment variables in a `.env` file in the root directory:
   - `OPENAI_API_KEY`: Your OpenAI API key.
   - `SERPER_API_KEY`: Your Serper API key for web search capabilities.

## Usage

1. Open `src/market_reserach_crew/main.py`.
2. Update the `product_idea` string inside the `inputs` dictionary with your specific product concept.
3. Run the crew from the root directory:
   ```bash
   crewai run
   ```

The final output will be generated and saved as a markdown report in `reports/report.md`.
