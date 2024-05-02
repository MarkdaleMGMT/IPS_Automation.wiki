
Welcome to the Investment Policy Statement ("IPS") Automation Project

## Our Background

We’re a family office based in Toronto that provides financial services to wealthy investors. One of our business goals is to automate more of our services.

The goal of this project is to **_automate the creation of Investment Policy Statements so that anyone can generate a useful Investment Policy for themselves in the time it takes them to fill out an online form._**

To learn more about us and what we do, visit our website by [Clicking Here](https://markdalefinancialmanagement.com/).

## How The Program Works:

This script is designed to automate the creation of Investment Policy Statements (IPS) based on responses provided in a Google Sheet. It begins by defining a point system for each answer category, such as age group, investment goals, risk tolerance, etc. These categories are associated with specific point values based on the responses provided.

The script then extracts relevant information from the Google Sheet, such as the investor's name, timestamp, email, and responses to various questions related to their financial situation and investment preferences. It processes these responses to calculate total points for each investment category.

Additionally, the script assigns a risk score and risk tolerance level based on the responses provided, determining the types of securities permissible for investment and the time horizon for investment goals. It also determines the home market and frequency of review based on certain responses.

Using this collected data, the script generates a personalized Investment Policy Statement in a Google Docs template. It replaces placeholders in the template with the extracted information and embeds a pie chart representing the relative percentages of different investment categories. Finally, it converts the modified document to PDF, attaches it to an email, and sends it to the investor.