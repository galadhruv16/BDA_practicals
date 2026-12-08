# Experiment 10: R CSV Processing & ggplot2

```r
write.csv(data.frame(
  id = 1:6,
  name = c("Aman","Riya","Raj","Neha","Karan","Sara"),
  dept = c("IT","HR","IT","Sales","IT","Sales"),
  age = c(24,28,32,26,35,29),
  salary = c(50000,42000,65000,45000,72000,48000),
  years = c(1,3,6,2,8,4)
), "emp.csv", row.names = FALSE)

emp <- read.csv("emp.csv")
head(emp)
emp_sub <- emp[, c("name", "dept", "salary")]
summary(emp)

# install.packages("ggplot2")  # once if missing
library(ggplot2)

ggplot(emp, aes(x = age)) +
  geom_histogram(binwidth = 5,
    fill = "steelblue", color = "black") +
  labs(title = "Age Distribution",
       x = "Age", y = "Count")

ggplot(emp, aes(x = dept, fill = dept)) +
  geom_bar() +
  labs(title = "Employees per Department",
       x = "Department", y = "Count")

ggplot(emp, aes(x = dept, y = salary, fill = dept)) +
  geom_boxplot() +
  labs(title = "Salary by Department",
       x = "Department", y = "Salary")

ggplot(emp, aes(x = years, y = salary)) +
  geom_point(color = "red", size = 3) +
  labs(title = "Experience vs Salary",
       x = "Years at Company", y = "Salary")
```
