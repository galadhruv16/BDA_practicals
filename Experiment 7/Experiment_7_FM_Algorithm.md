# Experiment 7: Flajolet-Martin (FM) Algorithm

```python
stream = [1, 3, 2, 1, 2, 3, 4, 2]
R = 0
for x in stream:
    h = (3 * x + 1) % 16
    b = format(h, '04b')
    tz = 0 if h == 0 else len(b) - len(b.rstrip('0'))
    R = max(R, tz)
    print(f"x={x}  h={h:2d}  bin={b}  tz={tz}")
print("Actual Distinct :", len(set(stream)))
print("Max Zeros (R)   :", R)
print("Estimated (2^R) :", 2 ** R)

stream = [1, 3, 2, 1, 2, 3, 4, 2]

h = (3 * x + 1) % 16

b = format(h, '04b')

tz = 0 if h == 0 else len(b) - len(b.rstrip('0'))

R = max(R, tz)

print(... 2 ** R)
```
