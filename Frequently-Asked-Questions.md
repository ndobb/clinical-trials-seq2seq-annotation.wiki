# .temporality() versus .duration() versus .min_count()

**person_id** | **visit_id** | **diagnosis**  | **diagnosis_date**
--------------|--------------|----------------|-------------------
1             | A            | "tennis elbow" | June 10 2022
2             | B            | "tennis elbow" | Sept 9 2010  

 **person_id** | **visit_id** | **lab**           | **lab_date**  | **num_value**
--------------|---------------|-------------------|---------------|--------------
 1            | A             | "Platelets Count" | June 10 2022  | 550         
 2            | B             | "Hemoglobin A1c"  | Sept 9 2010   | 7.4         
 3            | C             | "Hemoglobin A1c"  | Aug 5 2020    | 6.9          
 3            | D             | "Hemoglobin A1c"  | Oct 20 2020   | 7.1         