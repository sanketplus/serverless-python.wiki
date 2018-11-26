Now let's setup CD pipeline using BitBucket. Make sure you have an account created on BitBucket.

First Create a repository by clicking + button on left penal. Name it as `serverless-python` and leave rest as defaults.

***

We will also create a file that is basically instructions on how to build and push our code.

```
# cd into your project dir
$ cd serverless-python

$ vim bitbucket-pipelines.yml

image: python:2.7

pipelines:
  default:
    - step:
        caches:
          - pip
        script: # Modify the commands below to build your repository.
          - pip install virtualenv
          - virtualenv venv
          - source venv/bin/activate
          - pip install zappa flask
          - zappa update dev
```

Let's push code to bitbucket
```
# initialize git repo
git init

# set origin to BitBucket and push the code :: Make sure to use your replace your username
git remote add origin git@bitbucket.org:<bitbucket-user-name>/serverless-python.git

git add bitbucket-pipelines.yml zappa_settings.json app.py
git commit -m "init commit"
git push -u origin master
```
***
Head Over to BitBucket repo page and click on `Pipelines` in left sidebar. It should say: 
```
Your configuration looks good!
Simply enable Pipelines to kick off your CI/CD pipeline.
```

Simply click on `Enable` button on the bottom right. Now you should be able to see it's building your code as per instructions given in YAML file.

Now go ahead, make your changes to app, commit and push, and see the build and deploy happening, all on it's own 😇 