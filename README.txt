# BlueWhale Site - Деплой

## Файлы в этой папке:

1. **index.html** - landing page
2. **logo-256.png** - логотип

---

## Быстрый деплой (Vercel):

### 1. GitHub
```bash
mkdir bluewhale-site
cd bluewhale-site
# Положи сюда index.html и logo-256.png

git init
git add .
git commit -m "BlueWhale site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/bluewhale-site
git push -u origin main
```

### 2. Vercel
```
1. vercel.com → Sign up with GitHub
2. New Project → Import bluewhale-site
3. Deploy (без настроек)
```

### 3. Custom Domain
```
Vercel → Settings → Domains → Add: bluewhale.pw
Добавь DNS записи у регистратора домена
```

### 4. Проверь
```bash
curl -I https://bluewhale.pw
curl -I https://bluewhale.pw/logo-256.png
# Оба должны вернуть 200 OK
```

---

## Что уже настроено:

- ✅ Contract: EQAIKeXbsmpbn2gMhxGXrz0esNlzueDdaeNA_Et2tVvS_YHQ
- ✅ Domain: bluewhale.pw
- ✅ DEX links: STON.fi и DeDust
- ✅ Minimal memecoin design

---

## После деплоя:

→ Создай PR в ton-assets (инструкция в DEPLOY_TO_PW.md)
