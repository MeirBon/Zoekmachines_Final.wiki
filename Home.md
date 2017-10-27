# Zoekmachines Final Assignment
- Barry Servaas, 10764321
- Buck Boon, 10549110
- Mèir Noordermeer, 11341335

[Presentation slides](https://prezi.com/view/uHYJ69GWeDDiatb5GyVi/)


## Initial Setup
#### Run an ElasticSearch instance
Either run your own instance or start one using docker:
run `docker-compose up` in the root of this project. 
Press `ctl+c` to exit, or run `docker-compose down`.

#### Put your Elastic config in config.json, example:
``` json
{
	"host": "127.0.0.1",
	"port": "9200",
	"username": "elastic",
	"password": "changeme"
}
```
# Table of Contents
1.  Introduction
2.  1.  [Explanation of Basic Search](https://github.com/MeirBon/Zoekmachines_Final/wiki/Basic-Search)
    2.  [Explanation of Advanced Search](https://github.com/MeirBon/Zoekmachines_Final/wiki/Advanced-Search)
3.  [Results](https://github.com/MeirBon/Zoekmachines_Final/wiki/Results)

# Introduction
In this project, a system is made that is meant to search through the entire corpus of questions and answers of the web-site "goeievraag.nl". The given corpus consists of 4 different files, which contain information about the answers, the questions, the categories of the questions and the users that manage these questions.

The provided information about the questions consists of: 
* the Id of the question, 
* the date at which it was asked, 
* the user that posted the question, 
* the category the question is in, 
* the question itself,
* the description of the question.

The provided information about the answers consists of:
* the Id of the answer,
* the date at which it was posted,
* the Id of the corresponding question,
* the answer itself,
* the amount of thumbs down the answer has,
* the amount of thumbs up the question has,
* whether or not the answer was chosen as the best answer to the question.