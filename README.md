# Srikoushikkamal Sridhar Babu

MSc in Big Data Management and Analytics, Griffith College Dublin. I build and deliver data pipelines on AWS and Spark with Python, PySpark and SQL, and I am looking for a first role in data engineering, data, databases or cloud in Ireland.

Before the master's I was Operations Manager at Snackjack, a food and snack business in India. I grew it from one outlet to five and split it into two formats, FoodJack and SnackJack, after analysing student purchase data against historical sales.

## Projects

**[Serverless data pipeline on AWS](https://github.com/Srikoushikkamal/serverless_data_pipeline_aws)**
My MSc dissertation, delivered end to end. A file landing in S3 triggers EventBridge and a Lambda, which starts a Glue (PySpark) job that applies a schema, removes duplicates and writes Parquet for Athena. Validated at 75,310 orders across 7 tables with no duplicates. IAM least privilege, unit tests and CI with GitHub Actions. AWS, PySpark, Python, SQL.

**[Snackjack case study](https://github.com/Srikoushikkamal/snackjack-case-study)**
The problems I dealt with running five campus food spots in Coimbatore (star dishes, students switching in groups, upselling, waste against the college calendar, veg against chicken, a spot with no stove), each as one simple loop: what was wrong, what the numbers said, what I changed and whether it worked. SQL on rebuilt records, Python, pandas.

**[Classroom attendance from a group photograph](https://github.com/Srikoushikkamal/smart_attendance_face_rec)**
Finds the faces in a class photo, matches them against reference photos and writes an attendance register. My final year project, published in IRJET in 2022, and rewritten in 2026 with tests after I found four bugs in the original. Python, OpenCV, dlib.

**[query-triage](https://github.com/Srikoushikkamal/query-triage)**
A PostgreSQL database with 8 million rows and three queries that are slow for three different reasons, each fixed and re-timed (up to 1000x faster). A tool, `triage.py`, reads the `EXPLAIN ANALYZE` output, asks an LLM for a fix and proves it by timing the query again, undoing it if it does not help. PostgreSQL, Docker, Python, SQL.

**[Dublin bus real-time data](https://github.com/Srikoushikkamal/Dublin_bus_prediction)**
Collects live trip updates from the National Transport Authority GTFS-R feed and reconciles them against the static timetable, with retries for feed gaps and checks for malformed or unmatched records. Python, pandas, pytest.

**Also built:** a Spark batch layer over about 7 million Irish traffic counter records (DataFrame API and Spark SQL), with results saved to Cassandra and M50 readings streamed through Kafka. Code coming to GitHub.

## Skills

- **Data:** Python, PySpark, SQL (PostgreSQL, T-SQL), Apache Spark, Spark SQL, Kafka, Cassandra, pandas, SSIS
- **Cloud:** AWS (S3, Lambda, Glue, Athena, EventBridge, CloudWatch, IAM), CI/CD with GitHub Actions, Git, Linux
- **AI tools:** Claude and Claude Code every day for building and debugging
- **Learning:** Docker

I speak English, Tamil, Hindi and Telugu.

## Contact

- Email: srikoushikkamal@gmail.com
- LinkedIn: [linkedin.com/in/Srikoushikkamal](https://linkedin.com/in/Srikoushikkamal)
- Portfolio: [srikoushikkamal.github.io](https://srikoushikkamal.github.io)

Outside work I write and produce music: [soundcloud.com/skkscores](https://soundcloud.com/skkscores)
