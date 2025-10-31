DevOps
- **Docker** 
- Kubernetes
**Data engineering**
- ETL
- Pipelines
- Airflow
Cloud
- **AWS**
Concept
- Model serving
- Experiment tracking
- CI/CD
- Model/data versioning
- Monitoring
- Cloud
Stack
- Docker
- Kubernetes
- Airflow
- Weight and Biases
- AWS: Lambda, S3, 
- DVC
- Github Actions
- Prometheus

Learn to build Docker images and run containers.

Pick up some basic AWS knowledge about IAM, S3, EC2, ECR and Lambda.

Learn to use GitHub actions. From here you can do basic CI/CD. Do some linting and package building checks when a pull request gets made.

When a branch gets merged with main, learn how GitHub actions can build and deploy a Docker image to AWS ECR.

From here, EC2 or Lambda can pick up your image and run an application. Maybe just start with a hello world Lambda application.

Now learn a data and model versioning tool like DVC.

Get some data and version it with DVC, using S3 as storage. Train a lightweight model and version it with DVC, using S3 as storage.

Write inference code for your model in a Lambda handler. Write a Dockerfile for your Lambda application. You can pull your model into the image using DVC. Check it all works locally.

Push the code and model.dvc to GitHub. Run it through all the aforementioned GitHub actions stuff. You'll end up with an image in ECR, containing your inference code and model.

Launch a Lambda using that image.

Now you can leave it at that, or add API Gateway over the top of it.

Congrats, you now have a whole CI/CD pipeline for deploying a machine learning model and putting it behind an API.

At this point you'll be annoyed with clicking buttons on the AWS console. Time to learn Terraform to set up your infrastructure as code.

If you've gotten this far, you can probably work out your own path from here.

