# AlumniMind
PolyU's AI-Powered Chief of Staff

Overview
AlumniMind is an intelligent AI knowledge assistant designed to eliminate institutional knowledge loss during leadership transitions and staff handovers at PolyU. Built on Microsoft Copilot Studio, it provides instant, natural-language access to policies, deadlines, handover notes, and historical decisions that would otherwise be buried across SharePoint folders and email threads. AlumniMind was developed as an entry to showcase how AI agents can transform institutional knowledge management and academic continuity for the Microsoft Agent Hackathon. 

"Eliminating knowledge gaps during leadership transitions and staff handovers, protecting academic continuity, and safeguarding student-led learning ecosystems."

# Repository Structure
Folder/File	Description

Assets/	Images, logos, branding, and media assets used in the agent

botcomponents/	Component configurations and UI elements for the Copilot bot

bots/	Core bot definitions, conversation flows, and dialog structures

dvtablesearchentities/	Data entity definitions for search indexing and knowledge retrieval

dvtablesearchs/	Search configurations and indexing settings for SharePoint content

[Content_Types].xml	Content type definitions for the solution package

customizations.xml	Customization settings and configuration overrides

solution.xml	Solution manifest file that defines the overall package structure

# Important Note
This repository contains the exported solution files only.

AlumniMind is built and runs exclusively on Microsoft Copilot Studio, as it was built for the Microsoft Agent Hackathon for Microsoft Student Ambassadors HK. It cannot be tested or run locally from these files alone. You can find a demonstration video in the repository instead. 

To test or deploy this agent, you need:

A Microsoft Copilot Studio license & access provided through the Microsoft Student Ambassador program for this agent. 

# The Problem
100% Role Turnover = 100% Knowledge Loss
When student executives, deans, or teaching staff transition out, critical institutional knowledge walks out the door with them. New leaders spend weeks—sometimes months—rediscovering:

Where are the policy documents?
What decisions were made last semester?
Why was that process changed?
When are the upcoming deadlines?

# The Solution
AlumniMind bridges the knowledge gap by providing:

FAQ & Policy Retrieval
Instantly answers logistical questions about deadlines, regulations, and procedures—sourced directly from indexed PolyU PDFs and SharePoint.
Example: "When is the add/drop deadline for Sem 1?"

Contextual Onboarding
Delivers role-specific historical context to incoming leaders—what past executives handled and why decisions were made.
Example: "What did the previous professor prioritize in Q2?"

Scope-Filtered Responses
A built-in PolyU-only topic filter ensures AlumniMind never goes off-script, politely declining off-topic queries.
Example: "What is the weather today?" → ❌ "I'm designed to assist with PolyU-related queries only."

# How It Works
User Query – User asks a question in natural language

Scope Filter – AlumniMind checks if the query is PolyU-related

Off-topic → Politely declined

On-topic → Continue

Knowledge Search – Searches indexed SharePoint docs, FAQs, policies, and handover notes

Curated Response – Delivers sourced answer with citations


# Responsible AI by Design
Feature	Description

No Fabrication	Never invents information

Source Citation	Always cites the source document

Off-Topic Refusal	Politely declines non-PolyU queries

Human Escalation	Escalates HR/legal queries to humans

Prompt Injection Protection	Secured against malicious inputs

# Who Benefits
User Group	Benefits

Student Executives	Streamlined handovers, instant FAQ access, operational support

Teaching Staff	Quick access to academic regulations and tailored teaching assistance

Student Organizations	Instant retrieval of alumni records and historical context

Deans & Leadership	Smooth transitions with full institutional memory

# Technical Architecture
Built on Microsoft Copilot Studio
Native support for Teams, Outlook, and SharePoint

Seamless integration with OneDrive for instant context
Deployable across university portals, Teams, and Outlook

Knowledge Sources
Indexed PolyU PDFs

SharePoint document libraries
Handover notes and historical records

FAQ databases
Policy repositories

Deployment
Quick Start
Open the agent in Microsoft Copilot Studio
Connect your SharePoint knowledge sources
Customize the scope filter for PolyU-specific topics

# Impact & Future Potential
Knowledge Retention: Critical knowledge stays accessible as staff, student leaders, and faculty transition

Onboarding Efficiency: New leaders grasp past decisions without lengthy handovers

Productivity Boost: Information retrieval from hours to seconds


# Project Contribution 
Arya Anil Munde

Lucy Li Canizio Gusamo

Muhammad Hassan

Parwardigar Chand 

# Acknowledgments
Built on Microsoft Copilot Studio

Powered by PolyU's SharePoint infrastructure

Developed to support PolyU's academic community


