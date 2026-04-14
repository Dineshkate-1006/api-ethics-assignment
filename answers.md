# Task 1 — Classify and Handle PII Fields
# 1. Classify each field as either Direct PII or Indirect PII.
**|    Field        | Type of PII   |**
  | --------------- | ------------- |
  | full_name       | Direct   PII  |
  | email           | Direct   PII  |
  | date_of_birth   | Indirect PII  |
  | zip_code        | Indirect PII  |
  | job_title       | Indirect PII  |
  | diagnosis_notes | Indirect PII  |

  # 2. For each field, state whether you would drop it, mask it, or pseudonymize it before sharing, and briefly justify your choice.
  |     Field       | Action                       | Justification                                                                |
  | --------------- | ---------------------------- | ---------------------------------------------------------------------------- |
  | full_name       | Drop                         | Directly identifies an individual; not needed for analysis                   |
  | email           | Drop                         | Highly sensitive and uniquely identifiable                                   |
  | date_of_birth   | Mask it                      | Useful for age analysis but exact date increases re-identification risk      |
  | zip_code        | Mask it                      | Full zip can identify individuals; partial retains regional value            |
  | job_title       | drop it                      | Not uniquely identifying and useful for analysis                             |
  | diagnosis_notes | Pseudonymize it              | May contain identifiers; retain medical value but remove personal references |


# Task 2 — Audit the API Script for Ethical Compliance
