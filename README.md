# Telecom Customer Churn Prediction

## پیش‌بینی ریزش مشتریان شرکت مخابراتی

## 1. Project Overview | معرفی پروژه

### English

This project aims to predict customer churn in a telecommunications company using machine learning algorithms.

The main goal is to identify customers who are likely to leave the company and understand the key factors associated with customer churn.

### فارسی

این پروژه با هدف پیش‌بینی ریزش مشتریان یک شرکت مخابراتی با استفاده از الگوریتم‌های یادگیری ماشین انجام شده است.

هدف اصلی، شناسایی مشتریانی است که احتمال ترک شرکت را دارند و بررسی عوامل مؤثر بر ریزش مشتریان است.

---

## 2. Dataset | مجموعه داده

### English

The project uses the Telco Customer Churn dataset.

- Total records: 7,043
- Target variable: Churn
- Task type: Binary Classification

### فارسی

در این پروژه از مجموعه داده Telco Customer Churn استفاده شده است.

- تعداد رکوردها: ۷۰۴۳
- متغیر هدف: Churn
- نوع مسئله: طبقه‌بندی دودویی

---

## 3. Data Preprocessing | پیش‌پردازش داده‌ها

### English

The following preprocessing steps were performed:

- Handling missing values
- Removing unnecessary columns
- Encoding categorical variables
- Splitting data into training and testing sets
- Feature scaling

### فارسی

مراحل زیر برای آماده‌سازی داده‌ها انجام شده‌اند:

- مدیریت مقادیر گمشده
- حذف ستون‌های غیرضروری
- تبدیل متغیرهای دسته‌ای به مقادیر عددی
- تقسیم داده‌ها به مجموعه آموزش و آزمون
- استانداردسازی ویژگی‌ها

---

## 4. Exploratory Data Analysis | تحلیل اکتشافی داده‌ها

### English

Exploratory Data Analysis (EDA) was performed to understand customer behavior and identify patterns related to churn.

### فارسی

با استفاده از تحلیل اکتشافی داده‌ها، رفتار مشتریان و الگوهای مرتبط با ریزش آن‌ها بررسی شده است.

---

## 5. Machine Learning Models | مدل‌های یادگیری ماشین

### English

Two classification algorithms were implemented:

- Logistic Regression
- Random Forest Classifier

### فارسی

برای پیش‌بینی ریزش مشتریان، دو الگوریتم طبقه‌بندی پیاده‌سازی شدند:

- رگرسیون لجستیک
- جنگل تصادفی

---

## 6. Hyperparameter Tuning | بهینه‌سازی مدل

### English

GridSearchCV was used to optimize the Random Forest model.

- Cross-validation: 5-fold
- Scoring metric: F1-score
- Parameters: n_estimators, max_depth, min_samples_split

### فارسی

برای بهینه‌سازی مدل Random Forest از GridSearchCV استفاده شد.

- اعتبارسنجی متقاطع: ۵ بخشی
- معیار ارزیابی: F1-score
- پارامترهای مورد بررسی: تعداد درخت‌ها، حداکثر عمق درخت و حداقل تعداد نمونه برای تقسیم گره

---

## 7. Model Evaluation | ارزیابی مدل‌ها

### English

The performance of both models was evaluated using the following metrics:

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 82.11% | 80.48% |
| Precision | 68.50% | 67% |
| Recall | 60.05% | 52% |
| F1-score | 64% | 58% |

### فارسی

عملکرد هر دو مدل با استفاده از معیارهای Accuracy، Precision، Recall و F1-score ارزیابی و مقایسه شد.

نتایج نشان می‌دهند که مدل Logistic Regression در معیارهای ارزیابی عملکرد بهتری نسبت به Random Forest داشته است.

بنابراین، در نتایج فعلی، Logistic Regression مدل برتر پروژه است.

---

## 8. Feature Importance | اهمیت ویژگی‌ها

### English

The most important features identified by the Random Forest model include:

1. TotalCharges
2. MonthlyCharges
3. Tenure
4. Contract
5. PaymentMethod_Electronic check

### فارسی

مهم‌ترین ویژگی‌های شناسایی‌شده توسط مدل Random Forest عبارت‌اند از:

۱. مجموع هزینه پرداختی مشتری

۲. هزینه ماهانه

۳. مدت زمان عضویت مشتری

۴. نوع قرارداد

۵. روش پرداخت الکترونیکی

### Feature Importance Visualization

![Feature Importance](results/feature_importance.png)

---

## 9. Conclusion | نتیجه‌گیری

### English

The results show that customer tenure, total charges, contract type, and monthly charges play important roles in predicting customer churn.

Logistic Regression achieved better performance than the optimized Random Forest model in the current evaluation.

### فارسی

نتایج پروژه نشان می‌دهند که مدت زمان عضویت مشتری، مجموع هزینه پرداختی، نوع قرارداد و هزینه ماهانه از مهم‌ترین ویژگی‌های مرتبط با پیش‌بینی ریزش مشتریان هستند.

همچنین مدل Logistic Regression در ارزیابی فعلی عملکرد بهتری نسبت به مدل بهینه‌شده Random Forest داشته است.

---

## 10. Tools and Technologies | ابزارها و فناوری‌ها

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code

---

**Author:** [Yasna Bakhshipour](https://github.com/yasnabakhshi1)