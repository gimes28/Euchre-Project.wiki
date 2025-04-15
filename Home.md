# EuchreIQ Fall Design Report

## Table of Contents
1. Project Description
2. User Interface Specifications
3. Test Plan and Results
4. User Manual
5. Spring Final PPT Presentation
6. Final Expo Poster
7. Assessment Essays
8. Summary of Hours and Justification
9. Budget
10. Appendix

## 1. Project Description

### Team members
 - Gabriel Imes: [imesgw@mail.uc.edu](imesgw@mail.uc.edu)
 - Travis Hurst: [hurstts@mail.uc.edu](hurstts@mail.uc.edu)
 - Simon Feist: [feistsp@mail.uc.edu](feistsp@mail.uc.edu)

Our project is a Euchre game web application designed to enhance the user gameplay with data-driven insights based on historical probabilities and current gameplay information. The web app has a user-friendly interface that allows players of all skillsets to utilize the data provided to make an informed decision. Using data analysis techniques, the program continuously analyzes card distribution and player actions to recommend optimal moves before the user plays a card. This application also features an AI-powered bot that plays against and with the user playing the best move available. This application aims to improve both the user's strategic understanding of Euchre and their winning potential through data-focused guidance.

## 2. User Interface Specification

### UI Design planning
 - [High level Specification](https://github.com/gimes28/Euchre-Project/blob/main/3.%20User%20Stories%20Design%20Diagrams/Design_Diagrams/D2_Diagram.png)
 - [Data Flow](https://github.com/gimes28/Euchre-Project/blob/main/3.%20User%20Stories%20Design%20Diagrams/Senior_Project_Data_Flow.png)
 - [Figma Designs](https://www.figma.com/design/GRIxBJPhHtChuTNPinvvK2/Senior-Design-Project---UI?node-id=0-1&p=f)

### Overview

![Game UI](https://github.com/gimes28/Euchre-Project/blob/main/3.%20User%20Stories%20Design%20Diagrams/Game_UI_3_25.png)

When specifying the User Interface for our web-based application we knew the most important aspect would be having a snapshot of the current game state which we would use to make our card predictions. This was accomplished by sending a JSON package to the backend which could be quickly ran through our assessment algorithms and then displayed to the User by the card ratings. 

1. The overall layout was then made to be the game board which would take up much of the available screen and contain all the game interactions and have the player choices displayed inside. The game cards for each player would be displayed and updated for each trick within the round.  Next we implemented tooltips which would open modal dialogs for each section and give new Users information on how the game is played and what each section means to them. This was then updated to be toggleable for more experienced players.
2. There was a top toolbar which would contain setting toggles for the User, also included were: login, user profile creation, an about page, to-dos which were useful for development, and an admin page which could be accessed and show data which we had collected from games played.
3. Finally, we had the bottom and right-hand panels. The right-hand panels showed previous tricks in each round and showed what card each player had played for previous tricks and the outcome of that trick. The bottom right showed the “Kitty” or cards not included in players hands that would be used for Trump suit selection. The bottom left panels would show the current Trump suit as well as the score of the current game.


## 3. Test Plan and Results

[Test Plan Specifications](https://github.com/gimes28/Euchre-Project/blob/Test-Manual-Play/10.%20Test%20Plan/Test%20Plan.docx)

## 4. User Manual

[User Manual and Documentation](https://github.com/gimes28/Euchre-Project/blob/main/App/euchreapp/APPSTART.md)

## 5. Spring Final PPT Presentation

[Spring Final Design Presentation.pptx](https://github.com/gimes28/Euchre-Project/blob/main/6.%20PPT%20Slideshow/Spring%20Presentation.pptx)

## 6. Final Expo Poster

[CEAS Expo Poster](https://github.com/gimes28/Euchre-Project/blob/Test-Manual-Play/6.%20PPT%20Slideshow/Senior_Design_EXPO_Poster.pptx)

## 7. Self-Assessment Essays

### Fall Semester Assessments
[Gabe Imes Self-Assessment Essay](https://github.com/gimes28/Euchre-Project/blob/main/7.%20Self%20Assessment%20and%20Contract/Capstone%20Assessment%20-%20Gabriel%20Imes.docx)

[Travis Hurst Self-Assessment Essay](https://github.com/gimes28/Euchre-Project/blob/main/7.%20Self%20Assessment%20and%20Contract/Capstone%20Assessment%20-%20Travis%20Hurst.docx)

[Simon Feist Self-Assessment Essay](https://github.com/gimes28/Euchre-Project/blob/main/7.%20Self%20Assessment%20and%20Contract/Individual%20Capstone%20Assessment%20-%20Simon%20Feist.docx)

### Spring Semester Assessments

[Gabe Imes Self-Assessment Essay](https://github.com/gimes28/Euchre-Project/blob/Test-Manual-Play/7.%20Self%20Assessment%20and%20Contract/Self%20Assessment%20-%20%20Gabriel%20Imes.docx)

[Travis Hurst Self-Assessment Essay](https://github.com/gimes28/Euchre-Project/blob/main/7.%20Self%20Assessment%20and%20Contract/Travis%20Hurst%20-%20Self%20Assessment%20%236.docx)

[Simon Feist Self-Assessment Essay](https://github.com/gimes28/Euchre-Project/blob/main/7.%20Self%20Assessment%20and%20Contract/Final%20Self%20Assessment%20-%20Simon%20Feist.pdf)

## 8. Summary of Hours and Justification

### Fall Semester Hours
Gabe Imes Hours
* (3) Whole team - Specify and design system architecture
* (3) Whole team - Specify and design data model
* (3) Whole team - Research and document database software and data storage
* (8) Gabe - Design database software and data storage tables
* (16) Gabe - Develop database and data storage tables
* (14) Gabe - Develop probability calculations from database tables
* (5) Whole team - Validate working model for initial euchre game

Total Hours = 49

Travis Hurst Hours
* (3) Whole team - Specify and design system architecture
* (3) Whole team - Specify and design data model
* (3) Whole team - Research and document database software and data storage
* (5) Travis - Research and document application and user interface framework
* (8) Travis - Design and specify application user actions
* (24) Travis - Develop application user interface(euchre game only)
* (5) Whole team - Validate working model for initial euchre game(front-end game play)

Total Hours = 51

Simon Feist Hours
* (3) Whole team - Specify and design system architecture
* (3) Whole team - Specify and design data model
* (3) Whole team - Research and document database software and data storage
* (5) Simon - Research and document AI/Automated bot integration
* (8) Simon - Design and specify admin view of application
* (24) Simon - Develop AI/automated bot for initial euchre game
* (5) Whole team - Validate working model for initial euchre game

Total Hours = 51

### Spring Semester Hours
Gabe Imes Hours
* (10) Whole team - Validate working model for initial euchre game
* (10) Gabe - Validate correct data transferred to database
* (12) Gabe - Validate correct data returned from database to user interface
* (12) Gabe - Refine AI/automated bot actions to increase probablility outcomes
* (7) Simon - Refine admin view to give more value to data

Total Hours = 51

Travis Hurst Hours
* (20) Whole team - Validate working model for initial euchre game(front-end game play)
* (8) Travis - Develop admin view for application with views of relevant data
* (16) Travis - Develop overlay for probability calculations
* (10) Travis - Refine user interface to include additional features

Total Hours = 54

Simon Feist Hours
* (10) Whole team - Validate working model for initial euchre game
* (8) Simon - Develop admin view for application with views of relevant data
* (10) Simon - Validate correctness of AI / automated bot actions for initial euchre game
* (12) Simon - Refine AI/automated bot actions to increase probablility outcomes
* (14) Simon - Refine admin view to give more value to data

Total Hours = 54

[Link to Time Effort Matrix](https://github.com/gimes28/Euchre-Project/blob/Test-Manual-Play/4.%20Project%20Tasks%20Timeline/Time_Effort_Milestone.xlsx)

[Link to Task List](https://github.com/gimes28/Euchre-Project/blob/Test-Manual-Play/4.%20Project%20Tasks%20Timeline/Tasklist.md)

## 9. Budget

[Budget](https://github.com/gimes28/Euchre-Project/blob/main/9.%20Budget/budget.md)

## 10. Appendix
[Repository](https://github.com/gimes28/Euchre-Project/tree/main/App/euchreapp)

[Design Diagrams](https://github.com/gimes28/Euchre-Project/tree/main/3.%20User%20Stories%20Design%20Diagrams)

[Self-Assessments and Team Contract](https://github.com/gimes28/Euchre-Project/tree/main/7.%20Self%20Assessment%20and%20Contract)

[Professional Biographies](https://github.com/gimes28/Euchre-Project/tree/main/8.%20Professional%20Biography%20Files)

[Project Tasks & Timelines](https://github.com/gimes28/Euchre-Project/tree/main/4.%20Project%20Tasks%20Timeline)

[Data Flow Diagram](https://github.com/gimes28/Euchre-Project/blob/main/3.%20User%20Stories%20Design%20Diagrams/Senior_Project_Data_Flow.png)

[Feature Impact Graph of RandomForest Model](https://github.com/gimes28/Euchre-Project/blob/Test-Manual-Play/6.%20PPT%20Slideshow/Feature_Impact_Graph.png)
