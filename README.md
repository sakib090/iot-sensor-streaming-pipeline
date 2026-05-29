# Real-Time IoT Sensor Streaming Pipeline

Built a real-time data pipeline that continuously ingests and processes live 
sensor readings from a smoke detection IoT device. The pipeline automatically 
detects high-risk conditions — such as elevated CO2 and humidity levels — flags 
potential fire alarm states, and tracks patterns over sliding time windows. 
Designed with fault tolerance in mind, meaning the system can recover from 
failures without losing data or reprocessing records. Deployed and tested on a 
cloud-based university cluster built to handle large-scale, high-frequency data 
streams.

## Tech Stack
- Apache Spark (PySpark)
- Spark Structured Streaming
- AWS S3
- Python

## Key Features
- Real-time socket stream ingestion at 1Hz frequency
- Watermarking for late data handling
- Sliding window aggregations (60s window, 30s slide)
- Stateful alarm-state counting
- Fault-tolerant checkpointing with recovery
- High-risk condition detection (CO2 + humidity thresholds)

## Dataset
IoT smoke detection sensor data streamed via socket source on a university 
Hadoop cluster.
