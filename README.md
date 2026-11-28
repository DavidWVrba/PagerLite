![PagerLite banner showing a patrol report moving from the field to supervisor review](assets/readme-banner.jpg)

# PagerLite

A patrol incident triage prototype. Submit a fictional report, review the suggested priority, and approve the report. Amazon Bedrock suggests priorities and writes summaries. The supervisor makes the approval decision.

## Run locally

```sh
python -m pip install -r requirements.txt
python -m flask --app app run
```

Open http://127.0.0.1:5000. With no Bedrock model configured, the app shows a report excerpt and leaves priority unassigned.

## Enable Amazon Bedrock

Set `AWS_REGION` to your AWS region and `BEDROCK_MODEL_ID` to an available text model or inference profile that supports the Bedrock Converse API. Use the AWS SDK credential chain (for example, an AWS CLI profile locally or an ECS task role on AWS). The identity needs `bedrock:InvokeModel` for the selected model or profile and its required resources. Keep AWS credentials out of the repository. Bedrock inference can incur charges.

## Container

Build with `docker build -t pagerlite .` and run the local demo with `docker run --rm -p 8080:8080 pagerlite`. The container listens on port 8080 by default. For an AWS-hosted demo, the image can run as an ECS task with a Bedrock-enabled task role and private access. Use fictional reports. The prototype has one shared review screen, and its in-memory reports reset on restart and are separate per process.
