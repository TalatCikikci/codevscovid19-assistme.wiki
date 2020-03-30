[[media/images/hand-icon1.png]]

# Welcome to AssistMe Wiki!

## About
AssistMe is a platform aiming to connect the people in need with people who can help. Specifically designed with the recent coronavirus outbreak in mind; it will allow people who cannot leave their home due to health risks to ask for help from people who are willing to provide it.

Our goal is to deliver a product that is highly usable by people of all technical capabilities, and is enjoyable and motivating to use by the volunteers.

## Deployment for the Development Environment  
You need to have [_Python_](https://www.python.org/) and [_npm_](https://www.npmjs.com/) installed on your system.  

In the terminal, navigate to the root folder of the repository and execute  
`pip install -r requirements.txt`  
This will install all the python packages required by the project.  
  
Navigate to the _frontend_ folder in the project root folder and execute  
`npm install`  
This will install all the node modules that are required by the project.

In the same directory; run  
`npm run build`  
and keep the terminal open.  

In another terminal, navigate to the root folder of the repository and run the following commands  
`python manage.py makemigrations`  
`python manage.py migrate`  
`python manage.py runserver`
and keep the terminal open. 

Your development environment should be up and running now.

## [Mockups](https://github.com/TalatCikikci/codevscovid19-assistme/wiki/Mocukps)  
## [User Stories](https://github.com/TalatCikikci/codevscovid19-assistme/wiki/User-Stories)