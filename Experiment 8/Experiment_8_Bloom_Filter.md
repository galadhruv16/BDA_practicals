# Experiment 8: Bloom Filter

```python
size = 10
bits = [0] * size

def hashes(s):
    v = sum(ord(c) for c in s)
    return [v % size, (3 * v + 1) % size, (7 * v + 5) % size]

for item in ["apple", "banana", "orange"]:
    for i in hashes(item):
        bits[i] = 1
    print(f"Inserted {item:7s} -> {hashes(item)}")

print("Bit Array:", bits)

for q in ["apple", "grapes", "banana"]:
    ok = all(bits[i] == 1 for i in hashes(q))
    print(f"Search {q:7s} {hashes(q)} ->",
          "Possibly Present" if ok else "Definitely Not Present")

size = 10
bits = [0] * size

def hashes(s):
  v = sum(ord(c) for c in s)
  return [v%size, (3*v+1)%size, (7*v+5)%size]

for i in hashes(item): bits[i] = 1

ok = all(bits[i] == 1 for i in hashes(q))

"Possibly Present" if ok else "Definitely Not Present"
```
