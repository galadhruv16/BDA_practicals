# Experiment 9: R Basics & Base Plots

```r
v <- c(10, 20, 30, 40)
print(v)
length(v)

rep(5, 4)
seq(20, 50, by = 10)
20:50

mean(20:60)
sum(51:91)

m1 <- matrix(1:20, nrow = 5, ncol = 4)
print(m1)

m2 <- matrix(1:9, nrow = 3, byrow = TRUE,
  dimnames = list(c("R1","R2","R3"), c("C1","C2","C3")))
print(m2)

m3 <- matrix(1:4, nrow = 2, byrow = FALSE,
  dimnames = list(c("A","B"), c("X","Y")))
print(m3)

r1 <- c(10, 20, 30); r2 <- c(40, 50, 60)
rbind(r1, r2)
cbind(c(1, 2, 3), c(4, 5, 6))

df <- data.frame(
  sub = c("Math","Sci","Eng","CS","BDA"),
  marks = c(85, 78, 90, 92, 88)
)
# Or: df <- read.csv("data.csv")

head(df)
summary(df)
cat("Mean:", mean(df$marks), "Median:", median(df$marks), "SD:", sd(df$marks), "\n")

barplot(df$marks, names.arg = df$sub,
  main = "5 Subjects Marks", xlab = "Subject",
  ylab = "Marks", col = "orange")

plot(1:5, df$marks, main = "Scatter Plot",
  xlab = "Index", ylab = "Marks", col = "blue", pch = 19)
hist(df$marks, main = "Marks Histogram", col = "lightgreen")
pie(df$marks, labels = df$sub, main = "Marks Pie Chart")
boxplot(df$marks, main = "Marks Box Plot", col = "yellow")
```
