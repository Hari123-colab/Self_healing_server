# Self-Healing Cloud Infrastructure using AWS

This project demonstrates an automated cloud monitoring and recovery system built using AWS Free Tier services.

## Architecture

User → EC2 Web Server → CloudWatch Monitoring → Alarm Trigger → Lambda Function → EC2 Restart → SNS Email Alert

## AWS Services Used

- EC2
- CloudWatch
- SNS
- Lambda
- IAM

## Features

- Web server hosted on EC2
- CPU monitoring using CloudWatch
- Email alerts via SNS
- Automatic EC2 restart using Lambda
- Fully implemented within AWS Free Tier

## Test

Generate CPU load:

yes > /dev/null &

Stop test:

killall yes