# Zoho Projects Integration

## Project Details

When using Zoho MCP tools, use these defaults:

- **Portal ID:** `802009154` (concretio)
- **Project ID:** `2075097000004123065` (Hubspot Scanner)
- **Project URL:** https://projects.zoho.com/portal/concretio#zp/projects/2075097000004123065/

## Default Task Owners

When creating tasks via Zoho MCP, assign to these three team members by default:

| Name | Email | ZPUID |
|------|-------|-------|
| Kartik Sharma | ksharma@concret.io | 2075097000000251195 |
| Pranita Bhati | bha.pranita@concret.io | 2075097000000252117 |
| Bhavya Jain | jain.b@concret.io | 2075097000001674163 |

## Task Creation Guidelines

When creating tasks via Zoho MCP, follow these guidelines:

### 1. Rich Text Formatting
- Always use **HTML format** (not Markdown) for task descriptions
- Use HTML tags like `<h2>`, `<h3>`, `<ul>`, `<ol>`, `<li>`, `<strong>`, `<code>`, `<p>`
- The Zoho Projects API accepts HTML in the description field

### 2. Priority
- Default priority is set to `low`
- Valid values are: `none`, `low`, `medium`, `high` (case-insensitive)
- Users can override the default priority by explicitly specifying it in their prompt
  - Example: "create a HIGH priority task..." or "create a task with medium priority..."
- If no priority is mentioned in the user's prompt, use the default value: `low`

### 3. Attachments/Images
- The MCP supports attachments via the `attachments` field (array of file IDs)
- Files must be uploaded to Zoho Projects first before referencing them
- For images/screenshots, embed them in HTML descriptions using `<img>` tags with:
  - Base64 data URIs, or
  - External URLs

## Team Members (ZPUIDs)

| ZPUID | Name | Email | Full Name |
|-------|------|-------|-----------|
| 2075097000000046003 | Abhinav | abhinav@concret.io | Abhinav Gupta |
| 2075097000000251195 | ksharma | ksharma@concret.io | Kartik Sharma |
| 2075097000000252117 | bha.pranita | bha.pranita@concret.io | Pranita Bhati |
| 2075097000001674163 | jain.b | jain.b@concret.io | Bhavya Jain |
| 2075097000000252133 | k.rajnish | k.rajnish@concret.io | Rajnish Kumar |
| 2075097000000252481 | sourabh | shrivastavasourabh@concret.io | Sourabh Shrivastava |
| 2075097000000262413 | mits | miagarwal@concret.io | Mitali Agarwal |
| 2075097000000203131 | ay.podar | ay.podar@concret.io | Ayush Podar |
| 2075097000000064001 | as.kumar | as.kumar@concret.io | Ashish Kumar |
| 2075097000000203137 | u.singhal | u.singhal@concret.io | Umang Singhal |
| 2075097000000252417 | akul.dhingra | akul.dhingra@concret.io | Akul Dhingra |
| 2075097000000262339 | andadheech | andadheech@concret.io | Anuja Dadheech |
