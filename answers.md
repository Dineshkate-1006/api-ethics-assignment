# Task 1 — Classify and Handle PII Fields
 ## 1. Classify each field as either Direct PII or Indirect PII.
  | Field           | Type of PII   |
  | --------------- | ------------- |
  | full_name       | Direct PII    |
  | email           | Direct PII    |
  | date_of_birth   | Indirect PII  |
  | zip_code        | Indirect PII  |
  | job_title       | Indirect PII  |
  | diagnosis_notes | Indirect  PII |


 ## 2. For each field, state whether you would drop it, mask it, or pseudonymize it before sharing, and briefly justify your choice.
  | Field           | Action                    | Justification                                                                |
  | --------------- | ------------------------- | ---------------------------------------------------------------------------- |
  | full_name       | Drop                      | Directly identifies an individual; not needed for analysis                   |
  | email           | Drop                      | Highly sensitive and uniquely identifiable                                   |
  | date_of_birth   | Mask it                   | Useful for age analysis but exact date increases re-identification risk      |
  | zip_code        | Mask it                   | Full zip can identify individuals; partial retains regional value            |
  | job_title       | Mask it                   | Not uniquely identifying and useful for analysis                             |
  | diagnosis_notes | Pseudonymize it           | May contain identifiers; retain medical value but remove personal references |


# Task 2 — Audit the API Script for Ethical Compliance
  two ethical or TOS violations
  
  ## problem - 1 : Hardcoded API Key
  * API key is exposed in plain text
  * Security risk (can be misused if leaked)
  
  solution - 

```import os```

```import requests```

```API_URL = "https://healthstats-api.example.com/records"```

```API_KEY = os.getenv("API_KEY")  # stored securely in environment variable```

```response = requests.get(API_URL, params={"page": 1, "key": API_KEY})```


 ## problem - 2 : Excessive Data Scraping (No Rate Limiting / Consent)
 * L ooping through 100 pages without delay
 * May violate API Terms of Servic

 solution - 

 ```import time```
 
 ```import requests```

```records = []```

```for page in range(1, 101):```

```response = requests.get(API_URL, params={"page": page, "key": API_KEY})```
    
```if response.status_code == 200:```
    
```data = response.json()```
        
```records.extend(data.get("results", []))```
        
```else:```
    
```break  # stop if error occurs```

```time.sleep(1)  # respectful rate limiting```
