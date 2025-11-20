```Python
Du har dessa branches:

ai
backend
frontend
game
```

Och du vill merge:a dem in i main så att de hamnar i:

```
main/ai/
main/backend/
main/frontend/
main/game/
```


# ✅ **Steg-för-steg exakt kommandolista**

## **1. AI → main/ai/**

```bash
git switch main
git read-tree --prefix=ai/ -u ai
git commit -m "Merge ai branch into ai/ directory"
```

---

## **2. Backend → main/backend/**

```bash
git switch main
git read-tree --prefix=backend/ -u backend
git commit -m "Merge backend branch into backend/ directory"
```

---

## **3. Frontend → main/frontend/**

```bash
git switch main
git read-tree --prefix=frontend/ -u frontend
git commit -m "Merge frontend branch into frontend/ directory"
```

---

## **4. Game → main/game/**

```bash
git switch main
git read-tree --prefix=game/ -u game
git commit -m "Merge game branch into game/ directory"
```

---

# 🧹 **Resultatet:**

I main kommer du få exakt:

```
MAIN
├── ai/
│      └── (filer från ai-branchen)
├── backend/
│      └── (filer från backend-branchen)
├── frontend/
│      └── (filer från frontend-branchen)
├── game/
       └── (filer från game-branchen)
```

Filerna i varje branch ligger fortfarande löst i sina egna branches — men dyker upp i rätt mapp i main.

---
