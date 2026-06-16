# Edulenza Founder Dashboard Automation

This project is an automated founder dashboard built using n8n, Google Sheets, Google Gemini, JavaScript, and Gmail.

The workflow automatically collects business data, calculates key metrics, generates an AI-powered CEO briefing, and sends the final report through Gmail.

## Workflow

Schedule Trigger  
→ Read Leads from Google Sheets  
→ Read Revenue from Google Sheets  
→ Read Tasks from Google Sheets  
→ Read Support Tickets from Google Sheets  
→ JavaScript Code Node  
→ Google Gemini  
→ Gmail Send Message  

## Dashboard Metrics

### Revenue
- Total sales
- MRR
- New enrollments

### Marketing
- Leads generated
- Converted leads
- Conversion rate
- Website traffic status

### Operations
- Open tasks
- Overdue tasks
- Intern productivity

### Customer Success
- Support tickets
- Unresolved tickets
- High-priority tickets
- Student satisfaction status

## Tools Used

- n8n
- Google Sheets
- Google Gemini
- Gmail
- JavaScript

## Output

The final output is a clean daily founder briefing delivered by email.

## Security Note

API keys, OAuth tokens, and private credentials are not included in this repository.
