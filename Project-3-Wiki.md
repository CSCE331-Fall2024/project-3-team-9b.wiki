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

    - **`decrementIngredients/`**:
      - **`route.ts`**:

    - **`employeeLookup/`**:
      - **`route.ts`**:

    - **`fetchAppetizers/`**:
      - **`route.ts`**:

    - **`fetchDrinks/`**:
      - **`route.ts`**:

    - **`fetchEmployees/`**:
      - **`route.ts`**:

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

