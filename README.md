# Healthcare Admissions Dashboard: Key Insights

Dataset: 56,000 admissions. Avg length of stay 15.51 days, avg billing $25.54K, 33.56% abnormal test results.

## 1. Admissions are evenly spread
By medical condition, all 6 conditions are around 9K admissions. By admission type, Elective, Emergency, and Urgent are each around 19K. By gender, split is 49.96% Male / 50.04% Female. No condition, admission route, or gender dominates.

## 2. Billing does not vary by case type
Avg billing stays around $25K whether sliced by medical condition, insurance provider, admission type, test result, or age group. Emergency admissions bill about the same as Elective, and Cancer about the same as Asthma.

## 3. Length of stay is uniform
Avg stay is around 15.5 days for every medical condition and every admission type. Emergency, Elective, and Urgent patients stay the same length on average.

## 4. Age is the one real pattern
Admissions rise sharply for 65+, the largest group at around 16.5K. Adult groups 18-64 are 11.5K to 13K each, while 0-17 is almost zero. This is an adult, older-patient dataset, not a general population sample.

## Limitation / Data Quality Note
The uniformity in billing and length of stay is not clinically realistic. In real hospital data, emergency care, cancer treatment, and older age would drive higher cost and longer stay. This suggests the dataset is synthetic / simulated with evenly distributed values, so conclusions should be treated as a dashboard demonstration, not operational hospital evidence.

## Tools Used
Power BI, DAX measures for Total Admissions, Avg Billing Amount, Avg Length of Stay, Abnormal %, and a calculated Age Group column with sort-by-column ordering.

## Files
- powerbi-healthcare-dashboard.pbix: interactive Power BI file
- powerbi-healthcare-dashboard.pdf: exported dashboard pages
