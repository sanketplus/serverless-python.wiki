## Setting up python environment 

Make sure python and pip are installed. Change directory to your workspace and execute following

```
mkdir serverless-python
cd serverless-python
virtualenv venv
source venv/bin/activate
pip install flask zappa
```

Let's create Hello World flask app and test it.
```
$ vim app.py

from flask import Flask

app = Flask('serverless-python')

@app.route("/")
def main():
    return "Alive!"

if __name__ == "__main__":
	app.run()

$ python app.py
```

## Creating IAM User
Head to [IAM Console](https://console.aws.amazon.com/iam/home?region=ap-south-1#/users)
1. Click `Add User`
2. Pick a user name and select `Programmatic access`. Next.
3. Select `Attach existing policies directly` and search for `AdministratorAccess` and select it. Next.
4. Do nothing. Next.
5. Review settings. Click `Create User` 

Make note of `Access key ID` and `Secret access key`. Export them as environment variables so that libraries can find and use them to access AWS.

```
export AWS_ACCESS_KEY_ID=<Access key ID>
export AWS_SECRET_ACCESS_KEY=<Secret access key>
```
Note: We are giving user Admin access for test account. Ideally only required permission should be given.