Recipe Recommender - SDG 2
A web application that helps users discover recipes based on ingredients they have available, supporting Sustainable Development Goal 2: Zero Hunger.

Features
Ingredient Selection: Users can add and remove ingredients they have available

AI-Powered Recommendations: Integrated with OpenAI API to generate recipe suggestions

Recipe Cards: Attractive display of recipes with images and descriptions

Paga Payment Integration: Secure payment processing for full recipe access

Responsive Design: Works seamlessly on desktop and mobile devices

MySQL Database: Stores recipes and payment information

Tech Stack
Frontend
HTML5

CSS3 (with Flexbox and Grid)

JavaScript (ES6+)

Backend
Python 3.x

Flask web framework

MySQL database

APIs

Setup Instructions
Prerequisites
Python 3.x

MySQL Server

OpenAI API account

Paga Business account

Installation
Clone or download the project files

Create a virtual environment:

bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
Install dependencies:

bash
pip install -r requirements.txt
Set up environment variables in a .env file:

text
OPENAI_API_KEY=your_openai_api_key
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=recipe_recommender
SECRET_KEY=your_secret_key
PAGA_CLIENT_ID=your_paga_client_id
PAGA_CLIENT_SECRET=your_paga_client_secret
PAGA_MERCHANT_ACCOUNT=your_paga_merchant_account
PAGA_TEST_MODE=True
Set up your MySQL database:

sql
CREATE DATABASE recipe_recommender;
Add meal images to the static/images/ folder

Run the application:

bash
python app.py
Open your browser and navigate to http://localhost:5000

Usage
Add Ingredients: Type ingredients you have in the input field and click "Add" or press Enter

Find Recipes: Click "Find Recipes" to get AI-generated recipe suggestions

View Recipe Details: Click "View Full Recipe" on any recipe card

Make Payment: Choose either Paga Mobile or Paga Web payment option to unlock the full recipe

Access Recipe: After successful payment, you'll be redirected to the complete recipe

API Integration
OpenAI API
The application uses OpenAI's GPT model to generate recipe suggestions based on the provided ingredients. The AI creates:

Recipe names

Ingredient lists with measurements

Brief descriptions

Cooking instructions

Image suggestions

Paga API
The application integrates with Paga's payment gateway for monetization:

Mobile payments (USSD)

Web payments (redirect to Paga checkout)

Payment status verification

Database Schema
Recipes Table
id (INT, Primary Key)

title (VARCHAR)

ingredients (TEXT)

description (TEXT)

instructions (TEXT)

image_suggestion (VARCHAR)

created_at (TIMESTAMP)

Payments Table
id (INT, Primary Key)

recipe_id (INT, Foreign Key)

reference (VARCHAR)

amount (DECIMAL)

status (VARCHAR)

created_at (TIMESTAMP)

Customization
Adding New Recipe Images
Add your meal images to the static/images/ folder

Name the images according to the AI's suggestions or update the image URLs in the code

Modifying Payment Amount
Edit the amount value in the initiate-payment route in app.py:

python
amount = 500  # Change this value (in Naira)
Styling Changes
Modify the CSS in static/css/style.css to customize the appearance of the application.

Troubleshooting
Common Issues
Database Connection Error

Verify MySQL is running

Check database credentials in .env file

OpenAI API Errors

Verify your API key is correct and has sufficient credits

Paga Payment Issues

Check your Paga merchant account credentials

Verify you're using test mode during development

Image Display Problems

Ensure images are in the static/images/ folder

Check image file names match the AI suggestions

Debug Mode
For development, you can enable debug mode in Flask by setting:

python
if __name__ == '__main__':
    app.run(debug=True)
Contributing
Fork the repository

Create a feature branch

Make your changes

Test thoroughly

Submit a pull request

License
This project is open source and available under the MIT License.

Support
For support or questions about this application, please contact the development team or create an issue in the project repository.

Future Enhancements
User authentication and profiles

Favorite recipes functionality

Social sharing capabilities

Meal planning features

Grocery list generation

Multi-language support

Dietary restriction filters

Acknowledgments
This project supports Sustainable Development Goal 2: Zero Hunger by helping users make the most of their available ingredients and reduce food waste.
OpenAI API for recipe generation

Paga API for payment processing
