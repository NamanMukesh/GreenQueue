# 🌍 AWS Cost & Carbon-Aware Scheduler  

A **web-based application** that helps users **optimize their AWS workloads** by selecting the most **cost-effective** and **environmentally friendly** AWS regions.  
The app integrates the **AWS Pricing API** and **Climatetrace API** to deliver smart recommendations based on **pricing** and **carbon emissions** data.  

---

## 🚀 Features  

✅ **AWS Pricing Integration** – Fetches real-time pricing data based on user inputs.  
✅ **Cost Optimization** – Compares prices across AWS regions to find the most economical option.  
✅ **Carbon-Aware Scheduling** – Uses Climatetrace API data to recommend greener AWS regions with lower carbon emissions.  
✅ **Secure Credentials** – AWS credentials and API keys are securely managed via environment variables.  
✅ **Interactive UI** – Built with Next.js for a fast, responsive, and intuitive user experience.  

---

## 🧠 How It Works  

1. Users **select** an AWS service and input their preferences.  
2. The app **retrieves live pricing data** from the AWS Pricing API.  
3. It **fetches carbon emissions data** for each region from the Climatetrace API.  
4. The system **analyzes** both datasets to identify the most **cost-effective and eco-friendly** AWS region.  
5. Users get **clear recommendations** for deploying sustainable workloads.  

---

## 🛠️ Technologies Used  

| Technology | Purpose |
|-------------|----------|
| **Next.js** | Framework for building optimized React applications |
| **React & JavaScript** | Core frontend logic and interactivity |
| **AWS Pricing API** | Retrieves real-time AWS pricing details |
| **Climatetrace API** | Provides carbon emission data by region |
| **Axios** | Handles HTTP requests efficiently |
| **Environment Variables (.env)** | Securely stores credentials |

---

## ⚙️ Installation & Setup  

### 1. Clone the repository  
```bash
git clone https://github.com/yourusername/aws-cost-carbon-aware-scheduler.git
cd aws-cost-carbon-aware-scheduler
```
### 2. Install dependencies
```bash
npm install
```
### 3. Set up environment variables
```bash
AWS_ACCESS_KEY=your_aws_access_key
AWS_SECRET_KEY=your_aws_secret_key
CLIMATETRACE_API_KEY=your_climatetrace_api_key
```
### 4. Run the development server
```bash
npm run dev
```

---

## 🌱 Example Use Case

A company wants to deploy an EC2 instance but isn’t sure which AWS region offers the best combination of low cost and low carbon footprint.
The scheduler compares AWS Pricing and Climatetrace data to recommend the optimal region for deployment.

---

## 🤝 Contributing

Contributions are welcome!
If you’d like to contribute, please fork the repository and submit a pull request.
