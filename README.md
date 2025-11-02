# SOC09109-2025-TR2---Group-Project
Napier University Group Project TR2 2025 - Drone Operations

This project is being undertaken by Napier University students, using Python and the Flask library to create a web application for our client. The application will allow them to import their flight data and export it into a PDF format.

## Badges
![GitHub License](https://img.shields.io/github/license/NikitaEdin/SOC09109-2025-TR2-Group-Project)
![GitHub Release](https://img.shields.io/github/v/release/NikitaEdin/SOC09109-2025-TR2-Group-Project?include_prereleases)


## Team Members
- **James Anderson**
- **Ramsay Foy**
- **Nikita Lanetsky**
- **Thomas Smith**
- **Rachael Banks**
- **Aaron Whiteside**

## Links
- [Project Brief](Documents/projectBrief.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Task Board](https://zube.io/napier-366/drone-operations/w/workspace-1/kanban)
- [Moodle Link](https://moodle.napier.ac.uk/course/view.php?id=49743)


## RUNNING APP ## 
navigate to folder where dockerfile is located

## Docker Commands
To build and run the Docker container:

### Build the Docker image
```
docker build -t flask-app .
```

### Run the Docker container
```
docker run -p 5000:5000 flask-app
```


#### gunicorn ####

## GUNICORN
navigate to folder

cd /mnt/d/droneapp/plane_app-main


## Create the virtual enviroment
python3 -m venv venv


## ACTIVATE VIRTUAL ENVIROMENT (WSL WINDOWS)

source venv/bin/activate

## Install python dependencies

pip install --upgrade pip
pip install -r requirements.txt
pip install gunicorn

## lOAD ENVIROMENT VARIABLES
export $(cat .env | xargs)

## RUN GUNICORN

gunicorn -w 4 -b 127.0.0.1:8000 run:app

## IN BROWSER

http://localhost:8000


## Starting Ngninx

sudo systemctl start nginx



#### Stopping Gunicorn ####

sudo pkill -TERM gunicorn


## Stopping nginx 

sudo systemctl stop nginx



