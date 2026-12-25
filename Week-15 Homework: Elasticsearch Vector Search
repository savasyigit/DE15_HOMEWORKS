# Vector Search Homework


- Datasets shared in learning platform

## The Problem

An online store sells beauty products. Customers write reviews for the products they buy. The store wants
a search box where a customer types what they need in their own words, for example "gentle shampoo for
sensitive scalp", and gets the products that fit.

A keyword search is not enough for this. It only finds the records that contain the same words. A product
whose reviews say "mild, does not irritate my skin" is a good answer, but it does not contain the word
"gentle", so a keyword search misses it.

## Your Task

Build a semantic search on the product reviews of this store. A semantic search compares the meaning of
the query with the meaning of the records, not their words.

You do it in four steps:

1. Join the reviews with the product metadata, so every review knows its product title and category.
2. Turn every review into an embedding (a vector of 384 numbers) with a SentenceTransformers model.
3. Store the reviews and their embeddings in an Elasticsearch index.
4. Write a search function that turns a query into an embedding and returns the closest reviews. Run it
   with the four given queries.

Everybody works on the same dataset, so your record counts and search results must match the expected
values given below.

## Dataset

The dataset is in the `data` folder of this homework. It is a fixed subset of the All Beauty category of
the Amazon Reviews 2023 dataset (https://amazon-reviews-2023.github.io/). Use these two files as they are.

| File | Content | Records |
|------|---------|---------|
| `data/reviews.jsonl.gz` | Product reviews written by customers | 540 |
| `data/meta.jsonl.gz` | Product metadata | 524 |

Both files are gzip compressed JSON Lines: one JSON object per line.

Fields of the reviews:
```
rating: Review rating (1-5)
title: Review title/summary
text: Full review text content
asin: Amazon product identifier
parent_asin: Parent product identifier
user_id: Anonymous reviewer ID
timestamp: Review date/time
helpful_vote: Number of helpful votes
verified_purchase: Boolean indicating verified purchase
```

Fields of the metadata:
```
main_category: Product category (e.g., "All Beauty")
title: Product title
average_rating: Product's average rating
rating_number: Total number of ratings
features: Product feature list
description: Product description
price: Product price
store: Brand/store name
details: Technical specifications
parent_asin: Parent product identifier
```

The reviews hold what customers think, but not the product name or the category. The metadata holds what
the product is, but no customer opinion. A useful search result needs both, which is why step 1 joins them.

## Requirements

### 1. Data Preparation (30 points)

- Read the two files.
- Left join them: reviews are the left table, metadata is the right table. Join `asin` of the reviews with
  `parent_asin` of the metadata.
- Both files have a `title` field. After the join, keep them apart: one is the review title, the other is
  the product title.
- Some reviews find no product in the metadata. After the join their product title and `main_category`
  are empty. Drop these records.
- Create a combined text field: `review title + review text + product title`, separated by one space.
  The embedding is generated from this field. A review alone is often too short ("Love it"), the
  product title gives the model the missing context.

  Example: `"Great quality Amazing shoes, very comfortable for running Nike Air Zoom Pegasus"`

You can use any data processing tool (pandas, polars, Spark, ...). The join logic is the same.

Expected record counts:

| Step | Records |
|------|---------|
| Reviews | 540 |
| After the left join | 540 |
| After dropping the records with missing fields | 500 |

### 2. Elasticsearch Setup (25 points)

- Create an index with a `dense_vector` field (384 dimensions, cosine similarity).
- Include these fields: `product_title`, `review_text`, `rating`, `main_category`.

### 3. Vector Search Implementation (25 points)

- Use the SentenceTransformers model `all-MiniLM-L6-v2`.
- Generate the embeddings locally for the 500 records.
- Index the records into Elasticsearch.
- Write a semantic search function: it takes a query text and returns the closest records.

### 4. Search Testing (20 points)

Run these four queries. For each query, show the top 3 results with the cosine similarity score.

- "moisturizing face cream"
- "long lasting lipstick"
- "anti-aging serum"
- "gentle shampoo for sensitive scalp"

Expected result of the first query:

```
Query: "moisturizing face cream"
1. Progressive Labs - MSM Rejuvenator Anti-Aging Skin Crm 6 oz - Score: 0.683 - Category: All Beauty
2. Retinol Face Moisturizer Cream Natural Facial moisturizing Cream 1.76 OZ with Ortho-Hydroxybenzoic Acid,VE for Hydrating,Repairing - Score: 0.656 - Category: All Beauty
3. Pure Facial Scrub for Sensitive Skin Natural Microdermabrasion Scrubber Exfoliator for Men & Women Perfect for Oily Dry Acne & Combination Skin Luxury Cream with Vitamin Rich Apricot Jojoba and Almond - Score: 0.612 - Category: All Beauty
```

If you followed the steps above, you get the same three products in the same order. The scores may differ
in the last digit.

## Deliverables

Submit a folder containing:

1. **Code** (Python files):
   - Data preparation and merging
   - Elasticsearch indexing with embeddings
   - Semantic search function

2. **README.md**:
   - Setup instructions
   - How to run your code

3. **Search results** (text or markdown file):
   - The three record counts of the data preparation step
   - The top 3 results of the four test queries, in the format shown above

## Grading Criteria

- **Data Processing** (30%): Correct merge and filtering, record counts match
- **Elasticsearch Setup** (25%): Working vector index configuration
- **Search Implementation** (25%): Working semantic search
- **Results Documentation** (20%): Clear test results and setup instructions

## Submission Guidelines

1. Create folder: `vector_search_hw_[your_name]`
2. Include: code files, README.md, search_results.txt
3. Zip and submit

## Solution

The solution and how to run it are in [solution.md](solution.md).
