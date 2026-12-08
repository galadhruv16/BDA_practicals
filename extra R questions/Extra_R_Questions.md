# Extra R Practice Questions (Q1-Q3, Q12-Q14)

```r
emp <- data.frame(
  id     = c(101, 102, 103, 104, 105),
  name   = c("Aman", "Riya", "Raj", "Neha", "Karan"),
  dept   = c("IT", "HR", "IT", "Sales", "HR"),
  salary = c(50000, 42000, 60000, 45000, 48000)
)

print(emp)
summary(emp)

emp <- data.frame(...)

id = c(101, 102, 103, 104, 105)

name = c("Aman", "Riya", ...)
dept = c("IT", "HR", ...)

salary = c(50000, 42000, ...)

print(emp)

summary(emp)

# --- File 1: Save as multiples.R ---
print_multiples <- function(n, count = 10) {
  for (i in 1:count) {
    cat(n, "x", i, "=", n * i, "\n")
  }
}

# --- File 2 / Console: Run in RStudio ---
source("multiples.R")
print_multiples(7)
print_multiples(5, 4)

Save as multiples.R

print_multiples <- function(n, count = 10) {

for (i in 1:count)

cat(n, "x", i, "=", n * i, "\n")

source("multiples.R")

print_multiples(7)
print_multiples(5, 4)

df1 <- data.frame(
  roll_no = c(1, 2, 3),
  name    = c("Aman", "Riya", "Raj"),
  class   = c("TE", "TE", "BE")
)

df2 <- data.frame(
  roll_no = c(1, 2, 3),
  subject = c("BDA", "ML", "BDA"),
  marks   = c(88, 92, 79)
)

merged_df <- merge(df1, df2, by = "roll_no")
print(merged_df)

df1 <- data.frame(roll_no=..., name=..., class=...)

df2 <- data.frame(roll_no=..., subject=..., marks=...)

merge(df1, df2, by = "roll_no")

print(merged_df)

my_list <- list(
  names  = c("Aman", "Riya", "Raj"),
  scores = c(85, 92.5, 78),
  passed = c(TRUE, TRUE, FALSE)
)

print(my_list)

list(...)

names = c("Aman", "Riya", "Raj")

scores = c(85, 92.5, 78)

passed = c(TRUE, TRUE, FALSE)

print(my_list)

# Option A: Clean Smooth Bell Curve (3 lines)
nums <- rnorm(1000, mean = 0, sd = 1)
plot(density(nums),
     main = "Normal Distribution Bell Curve",
     xlab = "Value", ylab = "Density",
     col = "blue", lwd = 2)

# Option B: Histogram + Overlaid Bell Curve
hist(nums, prob = TRUE, col = "lightblue",
     main = "Histogram with Bell Curve", xlab = "Value")
curve(dnorm(x, mean = mean(nums), sd = sd(nums)),
      add = TRUE, col = "red", lwd = 2)

nums <- rnorm(1000, mean = 0, sd = 1)

density(nums)

plot(density(nums), ..., lwd = 2)

hist(nums, prob = TRUE, ...)

curve(dnorm(x, mean(nums), sd(nums)), add = TRUE, ...)
```
