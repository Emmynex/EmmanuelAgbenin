# Emmanuel Agbenin

**Software Engineer · C#/.NET · Python · Applied AI**  
Plymouth, UK · [LinkedIn](https://www.linkedin.com/in/emmanuel-agbenin/) · [Email](mailto:agbeninemmanuel@gmail.com) · [Repositories](https://github.com/Emmynex?tab=repositories)

I build backend systems for payments, lending and customer communications. At Optimus Bank, I developed a shared notification API that supported more than **20,000 messages a day**. My work in applied AI focuses on computer vision, particularly how to identify and explain errors in medical image classification.

## About me

I studied Electrical and Electronic Engineering before moving into software engineering in banking. I later earned an **MSc in Artificial Intelligence with Distinction** from the University of Plymouth.

I like working on problems where the edge cases shape the design. What happens when a payment request arrives twice? Which X-rays does a model consistently misclassify? Those questions guide how I test software and evaluate models.

## Software engineering at Optimus Bank

As a software engineer in Nigeria, I worked with other developers to turn banking requirements into C# services, from database design and API implementation through testing and deployment.

- **Payments and reconciliation** — I implemented duplicate-request checks for an NIBSS-integrated payment service and built APIs that compared internal and external transaction records to flag discrepancies for investigation.
- **Lending** — I implemented salary-based borrowing limits, repayment schedules and adjustments for paydays falling on weekends. I also built an API for allocating funds across multiple tiers of agents.
- **Customer communications** — I built a notification API that other banking applications could reuse and deployed a background worker that sent personalised birthday messages.

## Selected projects

| Project | What I built |
| --- | --- |
| **OptiTicketing** | APIs for free and paid event registration. Each barcode could be redeemed only once. The platform supported live events in Lagos, including one at Lagos State University. |
| **OptiSurf** | A multi-restaurant backend for menus, reservations, orders and payments. I integrated Flutterwave, handled payment confirmations through a webhook and documented the APIs with OpenAPI. |
| **Water droplet tracking** | An academic computer vision project using Python and OpenCV to detect and track droplets across video frames. |

OptiTicketing and OptiSurf were professional projects at Optimus Bank. Their source code is private.

## MSc research · Musculoskeletal X-ray analysis

For my dissertation, I developed a multi-stage deep learning framework to detect abnormalities, identify anatomical regions and classify fracture types. I used Grad-CAM to inspect which image regions influenced predictions and integrated the models into a Django research prototype.

The anatomical classifier correctly identified **3,107 of 3,196 X-rays (97.22%)** on the held-out set. I examined the errors by anatomical region. Of the 29 misclassified forearm images, the model labelled 18 as elbows and 10 as wrists. That pattern made neighbouring regions a priority for further investigation.

I treated Grad-CAM heatmaps as a way to inspect model behaviour. They cannot establish the precise location of a fracture.

### BIOSIGNALS 2027

**Emmanuel Agbenin and Vassilis Cutsuridis**  
*Deep Learning for Musculoskeletal X-ray Analysis: Training Strategies, Classification Performance and Error Analysis*  
Accepted as a **short paper** for poster presentation at BIOSIGNALS 2027.

## Technical skills

| Area | Tools and methods |
| --- | --- |
| Backend development | C#, .NET, ASP.NET Core, Python, Django, JavaScript, REST APIs, background workers |
| Data and integration | SQL Server, MySQL, Azure Cosmos DB, webhooks, Swagger/OpenAPI |
| AI and computer vision | PyTorch, OpenCV, DenseNet, ConvNeXt, transfer learning, ensemble methods, Grad-CAM |
| Testing and evaluation | Unit testing, Git, CI/CD, repeated validation splits, precision, recall, macro-F1, ROC-AUC |

**Certification** · Microsoft Certified: Azure AI Fundamentals (AI-900)

## What I’m working on next

My current focus is preparing the Django X-ray demo for my portfolio. My next project is an independent C# reconciliation service using synthetic invoices and payments. I plan to test how it handles duplicate imports, partial payments and ambiguous matches.

I’m also exploring retrieval-augmented generation (RAG), LangChain and LangGraph. My goal is to build an assistant that can look up an invoice, cite the relevant payment policy and draft a response for human review.

## Get in touch

I’m open to **C#/.NET backend and applied AI roles**, particularly in financial technology and healthcare. If you’re working on payment systems or computer vision, I’d be glad to [hear from you](mailto:agbeninemmanuel@gmail.com).
