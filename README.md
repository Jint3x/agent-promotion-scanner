[In Progress]

# AI Promotion Scanner

This project is an AI-powered application designed to extract and query information from PDF brochures of sales in shops. It allows users to easily find promotions on products they are interested in through a conversational interface.

## Features

*   **PDF Processing:** Ingests PDF brochures of sales from local files.
*   **Automated Extraction:** AI-powered extraction of product information, including name, price, and promotion details.
*   **Data Conversion:** Converts extracted data into a structured CSV format.
*   **Bilingual Support:** Provides product names in both Bulgarian and English.
*   **Conversational AI:** A chatbot interface to query the promotions in a natural way.
*   **Advanced Filtering:** Allows users to filter promotions by category, price, and other criteria.

## How it Works

1.  **Input:** The user provides a PDF brochure file or a path to it.
2.  **Processing:** The application copies the PDF to a designated folder (`[Specify Folder]`) and determines the validity dates of the brochure.
3.  **Extraction:** An AI agent parses the PDF, identifying and extracting details of each promotion.
4.  **Storage:** The extracted information is saved into a CSV file. The data includes:
    *   Product Name (Bulgarian)
    *   Product Name (English)
    *   Price
    *   `[Other extracted fields, e.g., discount percentage, validity]`
5.  **Interaction:** The user can then chat with an AI agent to ask questions about the available promotions. For example:
    *   "What are the promotions on dairy products?"
    *   "Show me all drinks under 5 BGN."
    *   "Are there any sales on organic vegetables?"

## Usage

`[Instructions on how to run the application and interact with the chatbot will be added here.]`

## Future Work

*   Support for more input formats (e.g., images, URLs).
*   `[Other future features to be added]`
