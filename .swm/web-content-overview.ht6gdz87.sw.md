---
title: Web Content Overview
---
# What is Web Content

Web Content in this project refers to the static HTML files that the OpenResty platform serves directly to users. These files form the user interface for basic interactions such as welcoming users and displaying error messages.

# Purpose of Web Content

The primary purpose of Web Content is to communicate the status and operational state of the OpenResty platform to users. For instance, the welcome page confirms that the platform is installed and running correctly, while error pages notify users of server issues and provide guidance for administrators.

# Key Web Content Pages

Two main static HTML pages illustrate the use of Web Content: the welcome page and the error page. The welcome page, located at <SwmPath>[html/index.html](html/index.html)</SwmPath>, displays a confirmation message that OpenResty is operational and includes links to documentation and commercial support resources. The error page, found at <SwmPath>[html/50x.html](html/50x.html)</SwmPath>, appears when the server encounters internal errors, informing users of the issue and advising administrators to review error logs.

# Structure and Styling

Both the welcome and error pages use basic HTML structure and styling to ensure a consistent and user-friendly presentation. This includes clear messaging and organized layout to help users quickly understand the platform status and next steps.

# How to Use and Extend Web Content

To customize or extend Web Content, developers can create or modify static HTML files within the `html` directory. These files should maintain clear structure and styling, include informative messages, and provide links to relevant resources. This approach ensures that users receive consistent and helpful information across different platform states.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTHVhT3BlbnJlc3R5JTNBJTNBR29waW5hdGhyZWRkeTY2" repo-name="LuaOpenresty"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
