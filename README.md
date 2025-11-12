# Bank Profitability Prediction on Distributed Multinode Cluster

A complete end-to-end big data analytics project that predicts bank profitability using a distributed Hadoop-Spark cluster. This project demonstrates enterprise-scale data processing, featuring a 4.5 GB dataset with 650,000+ records processed across multiple nodes.

## 🎯 Project Overview

This project tackles the challenge of predicting a bank's future profitability (profit or loss in the next year) based on current-year financial ratios. The dataset's massive scale (4.5 GB, 650,000+ records, 796 features) makes traditional single-machine processing impossible, necessitating a distributed computing approach.

### Key Achievement
**AUC Score: 0.949** - Demonstrating excellent model performance in distinguishing between profitable and loss-making banks, even with highly imbalanced data (90.6% / 9.4% split).

## 🏗️ Architecture

### Tech Stack
- **Cluster Infrastructure**: Hadoop Multi-Node Cluster
  - HDFS for distributed storage
  - YARN for resource management
- **Data Processing**: Apache Spark 2.4.8 with PySpark
- **Data Warehousing**: Apache Hive with MySQL metastore
- **Development Environment**: Jupyter Notebook
- **Machine Learning**: PySpark MLlib

### Cluster Configuration
- **Master Node**: NameNode + ResourceManager
- **Worker Nodes**: DataNodes + NodeManagers
- Multi-node setup with HDFS replication for fault tolerance

## 📊 Dataset

- **Size**: 4.5 GB CSV file
- **Records**: 650,000+
- **Features**: 796 financial metric columns
- **Target**: Binary classification (Profit vs Loss)
- **Class Distribution**: Highly imbalanced (90.6% profit, 9.4% loss)

## 🚀 Project Phases

### Phase 1: Infrastructure Setup
- Provisioned multiple VMs with master-worker architecture
- Configured Hadoop ecosystem (HDFS, YARN)
- Set up passwordless SSH for cluster management
- Configured core Hadoop XML files for multi-node operation

### Phase 2: Data Ingestion & Integration
- Ingested 4.5 GB dataset into HDFS
- Set up Apache Hive with external MySQL metastore
- Installed Apache Spark on all nodes
- **Critical Integration**: Connected Spark to Hive metastore
  - Copied `hive-site.xml` to Spark configuration
  - Added MySQL connector JAR to Spark

### Phase 3: Interactive Analysis Environment
- Installed Jupyter Notebook on master node
- Resolved system dependencies (`libffi-dev`, `python3-dev`)
- Integrated PySpark with Jupyter via environment variables
- Enabled seamless cluster-connected notebook sessions

### Phase 4: Data Cleaning & Feature Engineering
- Reduced 796 features to 74 key financial metrics
- Created target variable `ROA_next_year` using Spark Window Functions
- Engineered binary classification labels
- **Addressed Class Imbalance**: Implemented class weighting strategy
  - Majority class (Profit): weight = 0.104
  - Minority class (Loss): weight = 1.0

### Phase 5: Model Training
Built a complete PySpark MLlib Pipeline:
1. **Imputer**: Fills null values with column means
2. **VectorAssembler**: Combines 74 features into ML-ready format
3. **Logistic Regression**: Weighted classification model

Data split: 80% training, 20% testing

### Phase 6: Evaluation & Deployment
- **Accuracy**: 90.99%
- **AUC**: 0.949 (excellent discrimination capability)
- Saved trained pipeline to HDFS
- Created backup on local machine via SCP

## 📈 Results

The model achieved an **Area Under ROC of 0.949**, indicating excellent performance in distinguishing between profitable and loss-making banks. This high AUC score validates the effectiveness of:
- Distributed processing for large-scale data
- Class weighting strategy for imbalanced datasets
- Feature selection and engineering approach

## 🛠️ Setup Instructions

### Prerequisites
- Java (Hadoop runtime)
- Python 3.x
- Hadoop 3.x
- Apache Spark 2.4.8
- Apache Hive
- MySQL
- Jupyter Notebook

### Environment Configuration

Add to `~/.bashrc`:
```bash
export PYSPARK_DRIVER_PYTHON=jupyter
export PYSPARK_PYTHON=python3
export PATH="$PATH:$HOME/.local/bin"
```

### Install System Dependencies
```bash
sudo apt install libffi-dev python3-dev
pip3 install --upgrade pip setuptools wheel
pip3 install cffi jupyter
```

### Launch Cluster
```bash
# Format NameNode (first time only)
hdfs namenode -format

# Start HDFS
start-dfs.sh

# Start YARN
start-yarn.sh

# Verify cluster health
jps
```

### Launch Jupyter with PySpark
```bash
source ~/.bashrc
pyspark
```

## 📁 Project Structure

```
.
├── data/
│   └── ratios_data.csv (4.5 GB - not included in repo)
├── notebooks/
│   ├── data_cleaning.ipynb
│   ├── eda.ipynb
│   └── model_training.ipynb
├── models/
│   └── my_bank_model_HDFS/
├── config/
│   ├── core-site.xml
│   ├── hdfs-site.xml
│   ├── yarn-site.xml
│   └── hive-site.xml
└── README.md
```

## 🔑 Key Learnings

1. **Distributed Computing**: Successfully configured and managed a multi-node Hadoop cluster
2. **Big Data Processing**: Handled 4.5 GB dataset that couldn't be processed on single machine
3. **Integration Complexity**: Mastered Spark-Hive integration with external metastore
4. **Class Imbalance**: Implemented effective weighting strategy for 90/10 imbalanced data
5. **Production Pipeline**: Built reproducible MLlib pipeline with proper model persistence

## 📧 Contact

For questions or collaboration opportunities, please open an issue in this repository.

---

**Note**: Due to data size constraints, the original `ratios_data.csv` file is not included in this repository. The notebooks demonstrate the methodology which can be applied to similar financial datasets.
