# Heroku
## Arjun's Research
### Summary of what I have learned:
Heroku is a back-end deployment service that allows users to push a local app to a cloud platform. It is used for continuous integration (CI) deployment, and it allows users to build, run, and scale their apps. Heroku pairs well with git and GitHub and makes it easy to manage deployment versions. Setting up a Heroku application and repository only requires a couple CLI commands (I think it’s even easier of Heroku’s GUI). Heroku requires our python build to have a requirements.txt file that has details of the libraries and dependencies needed for the app. Heroku runs pip install on the requirements.txt.

#### Things I am still unsure about: 
How does Heroku deploy deal with app that have different codebases for front-end and back-end?

### Git Integration:
Git usage requires no fundamental change for tracking and pushing with Heroku. Instead of pushing to a remote GitHub repository, push to a remote Heroku repository, and that will deploy the app to the Heroku platform.

### GitHub Integration:
Enable GitHub Integration through Heroku by finding the app’s repository and adding it to the Deploy tab (in Heroku). We can choose to either manually deploy each version/update of our app, or we can set the deployment to be automatic (set to deploy a new version for each push/merge to the master branch).

#### Personal Suggestion: 
I think we should use GitHub-Heroku integration because it is a little bit easier to manage. In addition, we should setup automatic deployment, and have our GitHub master branch only update after a merged pull-request (no more pushing directly to master).

### Documentation:
[Heroku Documentation Overview](https://devcenter.heroku.com/categories/reference) <br/>
[Heroku Python Documentation](https://devcenter.heroku.com/categories/python-support)

#### More Links:
Some more useful links that can help us get started with Heroku <br/>
[Deploying with Heroku (Node.js)](https://www.codecademy.com/article/deploying-a-back-end-with-heroku) <br/>
[Heroku with Python and Flask](https://www.codecademy.com/article/deploying-a-flask-app)