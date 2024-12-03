# Project Wiki: Panda Express POS and Customer Ordering Kiosk

## Project Overview
Welcome to the `project-3-team-9b` repository! This project is a software solution designed for Panda Express to enhance operational efficiency and improve customer engagement. The system includes the following major components:

1. **Static Menu Board**: A visually engaging menu display that updates in real-time.
2. **POS System with Manager Statistics**: A robust point-of-sale system allowing managers to track inventory, employee productivity, and sales.
3. **Customer Ordering Kiosk**: A self-service kiosk for customers to place their orders quickly and easily.

---

## Project Folder Structure
This sections provides the breakdown and organization of our project. While it is clearly large that is due to the fact that this is a very large project and took roughly two months of effort. It is import to note that many of the small file received a quick and concise summary while the larger files that we spent more time on received the class and function breakdown. The following is the project breakdown into the several folders and many files that make it up:

### **`datasets/`**: Contains preprocessed datasets used to simulate customer queries and provide assistant responses for training or testing conversational assistants.
  - **`dataset_prepared.jsonl`**: A JSONL file containing simulated conversations about Panda Express menu items.
  
### **`scrums/`**: Contains meeting notes documenting the progress and tasks discussed during Scrum meetings.
  - **`Scrum 10/25.pdf`**: Discusses the first meeting, where the team set up project organization and task assignments.
  - **`Scrum 10/28.pdf`**: Reviews the first sprint's progress, including database interaction and basic feature implementation like the login page.
  - **`Scrum 11/4.pdf`**: Reflects on Sprint 1 accomplishments, detailing progress on manager and cashier views, and planning for Sprint 2.
  - **`Scrum 11/6.pdf`**: Discusses planning for Sprint 2, task assignments, and issues to address during the next phase of development.
  - **`Scrum 11/13.pdf`**: Updates the team on tasks for accessibility, styling, and APIs, as well as refining views and functionality.
  - **`Scrum 11/18.pdf`**: Focuses on progress with the shopping cart and manager view, along with accessibility improvements.
  - **`Scrum 11/20.pdf`**: Marks the completion of shopping cart functionality, Google authentication, and plans for dynamic pricing.
  - **`Scrum 11/22.pdf`**: Discusses major updates, including the manager view and additional features like chatbot API integration.
  - **`Scrum 11/25.pdf`**: A final check-in before the presentation, focusing on completing and testing tasks, especially related to the manager view and chatbot dataset.

### **`public/`**: Contains all image assets used across the project, including menu items, weather icons, and system graphics.
  - **Menu Items:**
    - **`ApplePieRoll.png`**: Image of Panda Express Apple Pie Roll dessert.
    - **`BeijingBeef.png`**: Beijing Beef dish with crispy beef and peppers.
    - **`BlackPepperSirloinSteak.png`**: Black Pepper Sirloin Steak entree.
    - **`BroccoliBeef.png`**: Broccoli and beef entree.
    - **`ChickenEggRoll.png`**: Fried Chicken Egg Rolls.
    - **`ChowMein.png`**: Panda Express Chow Mein side dish.
    - **`CreamCheeseRangoon.png`**: Cream Cheese Rangoons appetizer.
    - **`Dumplings.png`**: Dumplings served as an appetizer.
    - **`FriedRice.png`**: Classic Fried Rice side dish.
    - **`GrilledTeriyakiChicken.png`**: Grilled Teriyaki Chicken entree.
    - **`HoneySesameChickenBreast.png`**: Honey Sesame Chicken Breast entree.
    - **`HoneyWalnutShrimp.png`**: Honey Walnut Shrimp entree.
    - **`HotOnesBlazingBourbonChicken.png`**: Blazing Bourbon Chicken entree from Hot Ones.
    - **`KungPaoChicken.png`**: Kung Pao Chicken entree with peanuts and veggies.
    - **`MushroomChicken.png`**: Mushroom Chicken entree with vegetables.
    - **`StringBeanChickenBreast.png`**: String Bean Chicken Breast entree.
    - **`SweetFireChickenBreast.png`**: Sweet Fire Chicken Breast entree with pineapple.
    - **`TheOriginalOrangeChicken.png`**: Iconic Original Orange Chicken entree.
    - **`VeggieOrangeChicken.png`**: Plant-based Veggie Orange Chicken entree.
    - **`VeggieSpringRoll.png`**: Fried Veggie Spring Rolls served as an appetizer.
    - **`WhiteSteamedRice.png`**: Classic White Steamed Rice side dish.

  - **Drinks:**
    - **`Coca-Cola.png`**: Glass of Coca-Cola.
    - **`DietCoke.png`**: Glass of Diet Coke.
    - **`IcedTea.png`**: Glass of iced tea.
    - **`MinuteMaidLemonade.png`**: Glass of Minute Maid Lemonade.
    - **`Sprite.png`**: Glass of Sprite.
    - **`FantaOrange.png`**: Glass of Fanta Orange soda.
    - **`BottledWater.png`**: Bottled water available in Panda Express.

  - **Weather Icons:**
    - **`cloudy.png`**: Icon representing cloudy weather.
    - **`rainy.png`**: Icon representing rainy weather.
    - **`sunny.png`**: Icon representing sunny weather.

  - **Other Pictures:**
    - **`a_la_carte.png`**: Represents the customizable a la carte menu.
    - **`bigger_plate.png`**: Panda Express Bigger Plate combination image.
    - **`Bowl.png`**: Example of a Panda Express bowl option.
    - **`ShoppingCart.png`**: Icon representing a shopping cart.
    - **`MenuBoard.png`**: Screenshot of the Panda Express menu board.
    - **`Plate.png`**: Example of a Panda Express plate option.

### **`src/app`**:
  - **`_components/`**:
    - **`login.js`**: Manages Google Login, decodes JWT tokens, and fetches employee data from the backend.
    - **`logout.js`**: Handles Google Logout by clearing session data and providing user feedback.
    - **`shoppingCart.tsx`**: Displays and manages the shopping cart, including item adjustments and dynamic price updates.
    - **`shoppingData.tsx`**: Manages the data structure and logic for items in the shopping cart, including quantity updates and data synchronization.

  - **`api/`**:
    - **`chatBot/`**:
      - **`route.ts`**:
        - `POST(req: Request)`
          - **Purpose**: Handles POST requests to the API route, processes user input, and returns a response from the OpenAI API.
          - **Parameters**:
            - `req` (Request): The incoming HTTP request object containing the user's message in the body.
          - **Logic**:
            1. Parses the request body to extract the `message` field.
            2. Validates the presence of the `message`. If missing, returns a `400 Bad Request` response with an error message.
            3. Sends the message to the OpenAI API using the fine-tuned GPT-3.5-turbo model.
            4. Retrieves the assistant's reply from the API response.
            5. If the reply is missing, returns a `500 Internal Server Error` response with an error message.
            6. Returns the generated reply in a JSON response.
          - **Error Handling**:
            - Logs errors to the console and returns a `500 Internal Server Error` response if the request fails.

    - **`checkout/`**:
      - **`route.ts`**:
        - `POST(request: Request)`
           - **Purpose**: Processes a list of food items from the request, decrements their quantities in the database, and handles errors with 
             transaction management.
           - **Parameters**:
             - `request` (Request): The incoming HTTP request containing a JSON array of food names.
           - **Logic**:
             1. Establishes a connection to the PostgreSQL database using a connection pool.
             2. Begins a transaction with `BEGIN`.
             3. Iterates through the array of food names from the request body:
                - Executes an `UPDATE` query to decrement the quantity of each food item.
                - Throws an error if the food item is not found in the database.
             4. Commits the transaction if all updates succeed.
             5. Rolls back the transaction if any error occurs during processing.
             6. Releases the database client after the operation.
             7. Returns a success message or an error response depending on the outcome.
           - **Error Handling**:
             - Logs and rolls back the transaction on errors during processing.
             - Logs errors in establishing database connections or transaction handling.
             - Returns a `500 Internal Server Error` response if the operation fails.

    - **`decrementIngredients/`**:
      - **`route.ts`**:
        - `POST(request: Request)`
          - **Purpose**: Processes a list of customer orders, retrieves the ingredients required for each food item, and updates the ingredient inventory 
            in the database.
          - **Parameters**:
            - `request` (Request): The incoming HTTP request containing a JSON object with an `orders` array.
          - **Logic**:
            1. Extracts the `orders` array from the request body.
            2. Establishes a connection to the PostgreSQL database using a connection pool.
            3. Begins a transaction with `BEGIN`.
            4. Iterates through each order and its associated items:
               - Retrieves the `food_id` for each item.
               - Fetches the `ingredient_id` for all ingredients required for the food item.
               - Decrements the quantity of each ingredient in the database.
            5. Commits the transaction if all updates succeed.
            6. Rolls back the transaction if an error occurs during processing.
            7. Releases the database client after the operation.
            8. Returns a success message or an error response depending on the outcome.
          - **Error Handling**:
            - Logs errors encountered during database interactions or transaction handling.
            - Returns a `500 Internal Server Error` response if the operation fails.

    - **`employeeLookup/`**:
      - **`route.ts`**:
        - `POST(request: Request)`
          - **Purpose**: Looks up an employee in the database by email and returns their details.
          - **Parameters**:
            - `request` (Request): The incoming HTTP request containing a JSON object with an `email` field.
          - **Logic**:
            1. Extracts the `email` field from the request body.
            2. Validates the presence of the `email`. If missing, returns a `400 Bad Request` response.
            3. Queries the `employees` table in the database for the provided email.
            4. If a match is found, returns the employee's details (`employee_id`, `name`, `position`, `email`) in a JSON response.
          - **Error Handling**:
            - If no match is found, returns a `404 Not Found` response.
            - Handles errors by logging them and returning a `500 Internal Server Error` response.

    - **`fetchAppetizers/`**:
      - **`route.ts`**:
        - `GET()`
          - **Purpose**: Fetches all food items categorized as "appetizers" from the database.
          - **Logic**:
            1. Executes a parameterized SQL query to select all records from the `food` table where `type = 'appetizer'`.
            2. Returns the list of appetizers in a JSON response.
          - **Error Handling**:
            - Logs errors and returns a `500 Internal Server Error` response if the query fails.

    - **`fetchDrinks/`**:
      - **`route.ts`**:
        - `GET()`
          - **Purpose**: Fetches all food items categorized as "drinks" from the database.
          - **Logic**:
            1. Executes a parameterized SQL query to select all records from the `food` table where `type = 'drink'`.
            2. Returns the list of drinks in a JSON response.
          - **Error Handling**
            - Logs errors and returns a `500 Internal Server Error` response if the query fails.

    - **`fetchEmployees/`**:
      - **`route.ts`**:
        - `GET()`
          - **Purpose**: Fetches all employee records from the database.
          - **Logic**:
            1. Executes a SQL query (`SELECT * FROM employees;`) to retrieve all rows from the `employees` table.
            2. Returns the list of employees in a JSON response.
          - **Error Handling**
            - Logs errors and returns a `500 Internal Server Error` response if the query fails.

    - **`fetchEntrees/`**:
      - **`route.ts`**:

    - **`fetchInventory/`**:
      - **`route.ts`**:

    - **`fetchItemIngredientCount/`**:
      - **`route.ts`**:

    - **`fetchPeakSalesDay/`**:
      - **`route.ts`**:

    - **`fetchRealisticSalesHistory/`**:
      - **`route.ts`**:

    - **`fetchSides/`**:
      - **`route.ts`**:

    - **`fetchSizes/`**:
      - **`route.ts`**:

    - **`fetchWeather/`**:
      - **`route.ts`**:

    - **`fetchWeeklySalesHistory/`**:
      - **`route.ts`**:

    - **`fetchXReport/`**:
      - **`route.ts`**:

    - **`fetchZReport/`**:
      - **`route.ts`**:

    - **`finishCashierTransaction/`**:
      - **`route.ts`**:

  - **`appetizers/`**:
      - **`page.tsx`**:
        - **Purpose**: Displays available appetizers, handles user interactions for selecting items, and integrates with the shopping cart functionality.
          - **Key Features**:
            - **State Management**:
              - `appetizers`: Stores the list of fetched appetizers.
              - `selectedAppetizer`: Tracks the currently selected appetizer.
              - `shoppingData`: Context for managing cart items and pricing.
            - **API Integration**:
              - Fetches appetizers from the `/api/fetchAppetizers` endpoint and updates the `appetizers` state.
            - **Dynamic Rendering**:
              - Displays appetizers with details such as name, calories, stock status, and premium badge.
              - Applies visual indicators for selected and out-of-stock items.
            - **User Interaction**:
              - Allows users to select appetizers by clicking or using the "Enter" key.
              - Adds selected appetizers to the shopping cart, updating the cart context with new items and pricing.
          - **Function: `removeSpace(str: string): string`**
            - **Purpose**: Removes spaces from a given string.
            - **Parameters**:
              - `str` (string): The string to process.
            - **Returns**: A string without spaces.

  - **`cashierView/`**:
      - **`page.tsx`**:

  - **`chatBotView/`**:
      - **`page.tsx`**:

  - **`customerView/`**:
      - **`page.tsx`**:

  - **`drinks/`**:
      - **`page.tsx`**:

  - **`employees/`**:
      - **`page.tsx`**:

  - **`entrees/`**:
      - **`page.tsx`**:

  - **`inventory/`**:
      - **`page.tsx`**:

  - **`itemIngredientCount/`**:
      - **`page.tsx`**:

  - **`managerView/`**:
      - **`page.tsx`**:

  - **`menuBoardView/`**:
      - **`page.tsx`**:

  - **`peakSalesDay/`**:
      - **`page.tsx`**:

  - **`realisticSalesHistory/`**:
      - **`page.tsx`**:

  - **`sides/`**:
      - **`page.tsx`**:

  - **`weather/`**:
      - **`page.tsx`**:
      - **`WeatherWidget.tsx`**:

  - **`weeklySalesHistory/`**:
      - **`page.tsx`**:

  - **`xReport/`**:
      - **`page.tsx`**:

  - **`zReport/`**:
      - **`page.tsx`**:


### **Root Files**: The root directory contains configuration and setup files essential for managing and running the Panda Express POS project. Below is a detailed description of each file:
  - **`.env`**: Environment configuration file for storing sensitive data like API keys and environment variables.
  - **`.eslintrc.json`**: ESLint configuration file that enforces coding standards and best practices for the project. 
  - **`.gitignore`**: A file specifying files and directories to be ignored by Git.
  - **`next.config.ts`**: A configuration file for customizing the Next.js framework.
  - **`next-env.d.ts`**: A TypeScript declaration file for enabling type definitions specific to Next.js.
  - **`package.json`**: Metadata file for managing the project's dependencies, scripts, and settings.
  - **`package-lock.json`**: Locks the exact versions of dependencies installed, ensuring consistency across environments.
  - **`postcss.config.mjs`**: Configures PostCSS for processing CSS files and enabling Tailwind CSS.
  - **`README.md`**: A markdown file providing a high-level overview of the project.
  - **`tailwind.config.ts`**: Tailwind CSS configuration file for customizing the framework’s styling.
  - **`tsconfig.json`**: The TypeScript configuration file.
  - **`upload.py`**: A Python script used for uploading datasets and fine-tuning models using OpenAI's API.

