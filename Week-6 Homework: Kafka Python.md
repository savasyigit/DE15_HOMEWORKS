# QUESTIONS

## 1.
-  With Python do the following tasks:
    - Start from a collection of stocks that holds the ticker symbol, the latest price, and the direction (`UP` or `DOWN`) compared to the previous tick. For example:
    ```python
    stocks = [
        {"symbol": "AAPL",  "price": 182.35, "direction": "UP"},
        {"symbol": "MSFT",  "price": 415.20, "direction": "DOWN"},
        {"symbol": "TSLA",  "price": 248.17, "direction": "UP"},
        {"symbol": "GOOGL", "price": 159.88, "direction": "DOWN"},
        {"symbol": "NVDA",  "price": 875.10, "direction": "UP"},
    ]
    ```
    - Produce each item to a topic `stock-prices`, using the ticker symbol as the key and `price,direction` as the value.
    - With the Consumer, print the key, value, partition, timestamp information as following example.
```
Key: AAPL,  Value: 182.35,UP,   Partition: 0, TS: 1613224639352
Key: TSLA,  Value: 248.17,UP,   Partition: 1, TS: 1613224654849
Key: MSFT,  Value: 415.20,DOWN, Partition: 2, TS: 1613224661486
Key: GOOGL, Value: 159.88,DOWN, Partition: 2, TS: 1613224667044
```

## 2.
- Truncate topic1.
- Produce iris.csv using data-generator to topic1.
- Build a python consumer;
    - Consume from topic1.
    - Write the message content, topic name, partition number of each flower type in a separate file with its own name (`/tmp/kafka_out/<species_name_out.txt`>).
    - Write messages that do not belong to any of the three flower types in the `/tmp/kafka_out/other_out.txt` file.

Example result file tree:
```
tree /tmp/kafka_out/
/tmp/kafka_out/
├── other_out.txt
├── setosa_out.txt
├── versicolor_out.txt
└── virginica_out.txt
```

Example file content
```
 head /tmp/kafka_out/setosa_out.txt
topic1|2|0|0|5.1,3.5,1.4,0.2,Iris-setosa
topic1|2|1|2|4.7,3.2,1.3,0.2,Iris-setosa
topic1|2|2|3|4.6,3.1,1.5,0.2,Iris-setosa
topic1|2|3|9|4.9,3.1,1.5,0.1,Iris-setosa
topic1|2|4|16|5.4,3.9,1.3,0.4,Iris-setosa
topic1|2|5|29|4.7,3.2,1.6,0.2,Iris-setosa
topic1|2|6|32|5.2,4.1,1.5,0.1,Iris-setosa
topic1|2|7|36|5.5,3.5,1.3,0.2,Iris-setosa
topic1|2|8|40|5.0,3.5,1.3,0.3,Iris-setosa
topic1|2|9|41|4.5,2.3,1.3,0.3,Iris-setosa
```

## 3.
Write a python function that fulfills the following requirements.
- Arguments: KafkaAdminClient object, topic name, number of partitions and replication factor
- Do not take any action if there is a topic with the same name
- If there is no topic with the same name, it must create a topic using arguments

```
def create_a_new_topic_if_not_exists(admin_client, topic_name="example-topic", num_partitions=1, replication_factor=1):
    <YOUR CODE HERE>
```
