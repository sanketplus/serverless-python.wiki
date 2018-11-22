Now that we have our sample app ready, we will deploy our app to AWS Lambda. We will be using `zappa` to help accomplish this. What `zappa` does here is take the code and dependencies (those are in venv), pack them up and give it to AWS.

We will start by creating zappa config file.
```
$ vim zappa_settings.json

{
    "dev": {
        "app_function": "app.app", 
        "aws_region": "ap-south-1",
        "project_name": "serverless-python", 
        "runtime": "python2.7", 
        "s3_bucket": "serverless-python-lspe-<yourname>"
    }
}
```

Here `dev` corresponds to environment name. `app_function` is our flask app object. Also `s3_bucket` has to be unique globally.

It is also possible to generate this file using `zappa init` command. Once we have our file ready we can ask `zappa` to deploy it.

```
$ zappa deploy dev

Calling deploy for stage dev..
Downloading and installing dependencies..
 - markupsafe==1.1.0: Using locally cached manylinux wheel
Packaging project as zip.
Uploading serverless-python-dev-1542635929.zip (5.6MiB)..
100%|█████████████████████████████████| 5.88M/5.88M [00:03<00:00, 1.53MB/s]
Scheduling..
Scheduled ac8fc73c9fae56e5956e75836f7fcaef92822-handler.keep_warm_callback with expression rate(4 minutes)!
Uploading serverless-python-dev-template-1542635940.json (1.6KiB)..
100%|█████████████████████████████████| 1.66K/1.66K [00:00<00:00, 21.9KB/s]
Waiting for stack serverless-python-dev to create (this can take a bit)..
 75%|█████████████████████████████▎         | 3/4 [00:09<00:05,  5.15s/res]
Deploying API Gateway..
Deployment complete!: https://smz3lzc5f8.execute-api.ap-south-1.amazonaws.com/dev
``` 

This will create necessary AWS Lambda function and API Gateway and deploy code there. S3 is used to store code revisions. At the end of deployment, it also should give link using which we can access our function. From next time onwards, we will be doing `zappa update dev` since all required resources have been created.