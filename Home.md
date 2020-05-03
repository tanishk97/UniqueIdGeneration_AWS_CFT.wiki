Welcome to the UniqueIdGeneration_AWS_CFT wiki!

# Unique id generation and storing it, in AWS!! Cloudformation Template available below

This project helps you to generate unique id and store it in AWS (Amazon Web Services) without using UUID or any other libraries !!

This is created using all the basic PAAS services of AWS. There is always a requirement for many applications to use a random unique id in their flow. Here is a solution I have build which can be used by Serverless or Traditional or in any type of application. This is a simple and very cost-effective( free for most of the use-cases) solution. The code is written in python and deployed in AWS Lambda, and the best part is there are no external libraries used. 

Below is the snippet of the code:

```
import time
import random
import datetime  
import re
import boto3
import string
import os

def lambda_handler(event, context):
    tm = 2 #please increase the number of seconds i.e change 2 seconds to anything ( 0 < tm < maximum invocation time of lambda )
    t_end_time = time.time() + tm; 
    count = 0;
    thisset = set();
    
    while time.time() < t_end_time: 
        uniquetime = re.sub("[ .:-]", "", str(datetime.datetime.now()))
        
        # joining time with uniqueid generated to make it unique
        uniqueInteger = ''.join(random.choices(string.digits, k = 4)) + uniquetime
        
        thisset.add(uniqueInteger); 
        count= count + 1;
        
        
    print("Total numbers generated:(in 2 secs)",count);     
    print("length",len(thisset))   
    
    #checking for dupliacte values before entering into queue
    if len(thisset) == count:
        print("no.matched")
        for uniqnumber in thisset:
            
            sendinfifo(uniqnumber)
        
    else:
        print("discard")
    print("Completed")

def sendinfifo(uniqnumber):
    client = boto3.client('sqs')
    response = client.send_message(
    QueueUrl=os.environ['qurl'],
    MessageBody=str(uniqnumber),
    MessageGroupId='channelgroup'
    ) 
```

Explaining the above code.

* "tm"  is the number of seconds for which unique id will be generated. SO usually in 2 seconds anywhere between 11000 to 14000 id's are generated. The number of seconds can be reduced or increased, but ideally, 2 seconds are more than enough, but one can change it accordingly

* #line 16: is where the ids are generated for a given number of seconds

* #line 22 : "thisset" is a **set** variable. It's been declared as a set initially in the code. The property of set is that no duplicate data can be present in a single set. This helps to ensure the generated id is unique.

* #line 30 : to check in the length of generated set and number of iteration of while loop is equal. This also helps in making the id unique

* "sendinfifo" function is used to send the uniquely generated id to SQS queue (FIFO). The queue used here is not a standard queue, but a **FIFO**(First In First Out) with **Content-Based Deduplication** _Enabled_. The reason for doing this is to prevent the id being duplicate. The FIFO queue reads the message inside the and if there is any duplicate data present, it won't be inserted in the queue

* Above 3 points make triply sure that the id generated is unique.

* Also add the **Environment Variables** in your lambda as shown:

 ![](https://github.com/tanishk97/UniqueIdGeneration_AWS_CFT/blob/master/ev.PNG)


_**Note:- The above code can be written in NodeJS to make it perform faster and efficiently, but python is an easy language to understand and in NodeJS there is Async functionality which would be a completely different topic to explain**_

Alright!, So the above code is just a way to generate the unique id. But how to make it a robust solution that can be used in enterprise-level applications. Below is a Cloudformation Template that you can deploy in your account and it will setup an entire application that will generate unique id and store in SQS queue.

# CloudFormation Template [Click here](https://github.com/tanishk97/UniqueIdGeneration_AWS_CFT/upload/master) to download

![Please refer the images in the project](https://github.com/tanishk97/UniqueIdGeneration_AWS_CFT/raw/master/cft_parameter.PNG)

After you download, you will have to enter 1 parameter, i.e Number of ids you might expect at a given time in your queue, or what does your application demands. So if your application requires 1000 ids present in a given point of time then give the input as 1000, so there will be no less than 1000 ids in the queue.

Explaining the entire flow. 

![Please check the project for images](https://raw.githubusercontent.com/tanishk97/UniqueIdGeneration_AWS_CFT/master/architecture.jpg)

Use Case: 1000 ids required. Keeping 2000 id approx in the queue.

* There is a cloudwatch event, which will be triggered every 3 mins. This cloudwatch event will trigger a lambda, let's call it lambda A. 

* Lambda A will check if there are sufficient number of messages available in the queue or not. In this case, it will check if there are 2000 messages present. If yes, nothing will be done and will be checked again when next time the lambda is triggered. If no, this Lambda A will invoke Lambda B.

* Lambda B will generate the IDs and store them in the queue. Code snippet and explanation for Lambda B is given above.
* Please find the code snippet for Lambda A below:

```
import boto3
import os

def lambda_handler(event, context):
    # TODO implement
    client = boto3.client('sqs')
    lambda_client = boto3.client('lambda')
    
    response = client.get_queue_attributes(
        QueueUrl=os.environ['qurl'],
        AttributeNames=[
            'All'
        ]
    )
    print(response)
    
    mssg_count = response['Attributes']['ApproximateNumberOfMessages']
    
    # checking number of id's present in the queue
    min_no_id = os.environ['numberOfId']

    if(int(mssg_count) > int(min_no_id)):
        print("Enough id's")
    else:
        print("Generate more id's ")
        lambda_response = lambda_client.invoke(
            FunctionName=os.environ["lambdafunc"],
            InvocationType='Event'
        )
        
        print(lambda_response)
```

