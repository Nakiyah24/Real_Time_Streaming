# Real_Time_Streaming

This project demonstrates a **real-time data streaming pipeline** that:

- Generates synthetic e-commerce orders
- Streams them through Apache Kafka
- Stores them in PostgreSQL
- Visualizes them in a live dashboard

By the end of this guide, you'll have:

**Producer**: Generates fake orders every 0.5-2 seconds

**Kafka**: Message broker that handles the data stream

**Consumer**: Reads orders from Kafka and saves to database

**PostgreSQL**: Stores all order data

**Streamlit Dashboard**: Real-time visualization with charts and KPIs

**Live Dashboard Preview:**

- Total orders, sales value, conversion rates
- Sales by category, city, payment method
- Time-series trends
- Auto-refreshing every 5 seconds

```
kafka_realtime_pipeline/
├── docker-compose.yml
├── requirements.txt
├── producer.py
├── consumer.py
└── dashboard.py
```