## For Mac
- `ssh -i Visualization.pem ubuntu@52.32.185.132` = access ur remote computer's terminal

## For Windows
- Use Putty to change the Visualization.pem file into .ppk file and then access ur remote computer's terminal. [Link](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html)

## Links
- [website tutorial](https://scotch.io/tutorials/react-on-the-server-for-beginners-build-a-universal-react-and-node-app)
- [example website](https://judo-heroes.herokuapp.com/) & it's [code](https://github.com/lmammino/judo-heroes)

## Website
- [visualization-staging.herokuapp.com](https://visualization-staging.herokuapp.com/) = where u test ur code

## Command Line cheet sheet
`cd` = change into a folder  
`ll` = list everything in a folder that im looking at

## Command Line cheet sheet while on remote machine
`git push heroku-staging develop:master` = when typed inside your visualization_website folder this updates your website

## Visualization.pem
workspace = where the code is at

## Heroku
`heroku apps:create justin-d3 --remote heroku-production` = setup Heroku
`git push heroku-production master:master` = update website at https://justin-d3.herokuapp.com/
