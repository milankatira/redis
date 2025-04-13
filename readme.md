Here's a professional markdown summary based on the content in the PDF file you uploaded:



## Learning Objectives
This project covers key topics in building a scalable system using Redis. You will gain experience in:

- **Queues**
- **Pub/Sub (Publish-Subscribe)**
- **Redis** as a database and messaging system



## Pre-requisites
Before starting, ensure that **Docker** is installed on your machine.

---

## Project Breakdown

### **1. Queues**
Redis is used for handling queues efficiently. In the context of this project, queues simulate handling tasks like problem submissions, such as those on Leetcode, that need to be processed asynchronously.

#### **Redis as a Queue**
- **Push to Queue:**
  ```bash
  LPUSH problems 1
  LPUSH problems 2
  ```

- **Pop from Queue:**
  ```bash
  RPOP problems
  RPOP problems
  ```

- **Blocked Pop (with timeout):**
  ```bash
  BRPOP problems 0
  BRPOP problems 30
  ```

---

### **2. Pub/Sub (Publish-Subscribe)**
The **Pub/Sub** system in Redis allows for decoupling of message publishers and subscribers. In this project, the worker subscribes to a topic and processes problem submissions.

- **Subscribe to Topic:**
  ```bash
  SUBSCRIBE problems_done
  ```

- **Publish to Topic:**
  ```bash
  PUBLISH problems_done "{id: 1, ans: 'TLE'}"
  ```

---

### **3. Redis as a Database**
Redis can also act as a database for storing temporary data. However, it is important to note that Redis should not be used as your **primary database**.

- **Commands to Use:**
  ```bash
  SET mykey "Hello"
  GET mykey
  DEL mykey
  ```

- **Hash Operations:**
  ```bash
  HSET user:100 name "John Doe" email "user@example.com" age "30"
  HGET user:100 name
  HGET user:100 email
  ```

---

### **4. Setting up Redis Locally**
You can start Redis locally using Docker with the following commands:

- **Start Redis Container:**
  ```bash
  docker run --name my-redis -d -p 6379:6379 redis
  ```

- **Connect to Redis CLI:**
  ```bash
  docker exec -it container_id /bin/bash
  redis-cli
  ```

---

## Example Node.js Integration

### **Express Server**
Create an Express server that accepts problem submissions and pushes them to the Redis queue.

#### **Server Code:**
```typescript
import express from "express";
import { createClient } from "redis";

const app = express();
app.use(express.json());

const client = createClient();
client.on('error', (err) => console.log('Redis Client Error', err));

app.post("/submit", async (req, res) => {
    const problemId = req.body.problemId;
    const code = req.body.code;
    const language = req.body.language;

    try {
        await client.lPush("problems", JSON.stringify({ code, language, problemId }));
        res.status(200).send("Submission received and stored.");
    } catch (error) {
        console.error("Redis error:", error);
        res.status(500).send("Failed to store submission.");
    }
});

async function startServer() {
    try {
        await client.connect();
        console.log("Connected to Redis");
        app.listen(3000, () => {
            console.log("Server is running on port 3000");
        });
    } catch (error) {
        console.error("Failed to connect to Redis", error);
    }
}

startServer();
```

### **Worker Service**
Create a worker that pops submissions from the queue and processes them.

#### **Worker Code:**
```typescript
import { createClient } from "redis";

const client = createClient();

async function processSubmission(submission: string) {
    const { problemId, code, language } = JSON.parse(submission);
    console.log(`Processing submission for problemId ${problemId}...`);
    console.log(`Code: ${code}`);
    console.log(`Language: ${language}`);
    await new Promise(resolve => setTimeout(resolve, 1000));
    console.log(`Finished processing submission for problemId ${problemId}.`);
}

async function startWorker() {
    try {
        await client.connect();
        console.log("Worker connected to Redis.");
        while (true) {
            try {
                const submission = await client.brPop("problems", 0);
                await processSubmission(submission.element);
            } catch (error) {
                console.error("Error processing submission:", error);
            }
        }
    } catch (error) {
        console.error("Failed to connect to Redis", error);
    }
}

startWorker();
```

---

### **5. Assignment**
1. Create a **WebSocket server** that lets users connect and accepts one message containing the user's ID (without authentication).
2. The WebSocket server should subscribe to the **Pub/Sub** system and emit back events to the relevant user.

---

## Key Concepts and Redis Features

### **Redis Persistence Options:**
- **RDB (Redis Database File):** Takes point-in-time snapshots of your data at specified intervals.
- **AOF (Append Only File):** Logs every write operation for durability.

### **Redis as a Cache vs. Database:**
While Redis can be used as a database, it is not suitable for all data storage needs. It works best for data that needs fast read and write operations with high availability, but it should not be relied upon as your primary persistent database.

---

## Useful Links:
- [Redis Documentation](https://redis.io/)
- [Redis Node.js Client](https://www.npmjs.com/package/redis)
