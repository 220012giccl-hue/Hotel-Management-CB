# Git Command Guide (HMS Project)

Aapne apne project ke doran yeh tamaam Git commands seekhi hain. Har command ka maqsad Roman Urdu mein niche likha hai:

### 1. `git init`
Iska matlab hai **"Git Shuru Karo"**. Pehli baar apne project folder ko Git repository banane ke liye yeh command use hoti hai.

### 2. `git add .`
Iska matlab hai **"Sari files tayyar karo"**. Yeh command aapki files ko commit ke liye stage (ready) kar deti hai.

### 3. `git commit -m "aapka message"`
Iska matlab hai **"Version Save karo"**. Yeh aapke code ka aik naya snapshot (Version) bana deta hai aik message ke saath.

### 4. `git remote add origin <url>`
Iska matlab hai **"GitHub se link karo"**. Yeh aapke computer ke Git ko online GitHub repository ke saath connect kar deta hai.

### 5. `git push -u origin master`
Iska matlab hai **"Online bhej do"**. Yeh aapka save kiya hua code GitHub par upload kar deta hai.

### 6. `git checkout -b branch-name`
Iska matlab hai **"Nayi Gali (Branch) banao"**. Yeh aik alag rasta (branch) banata hai taake aap main code ko kharab kiye baghair naya design try kar sakein.

### 7. `git diff`
Iska matlab hai **"Farq dekho"**. Yeh aapko dikhata hai ke aapne purane code aur naye code mein kya tabdeeli ki hai.

### 8. `git checkout <commit-id>`
Iska matlab hai **"Time Machine"**. Is command se aap kisi bhi purane version par wapis ja kar apna purana code dekh sakte hain.

### 9. `git checkout master`
Iska matlab hai **"Wapis aaj mein aao"**. Agar aap kisi purane version par hain, toh is command se aap wapis apne main (latest) code par aa jate hain.

### 10. `git log --oneline`
Iska matlab hai **"History ki list"**. Yeh aapko aapke sare purane versions (commits) ki aik choti list dikhata hai.

### 11. `git pull origin master`
Iska matlab hai **"Online se naya kaam lao"**. Agar GitHub par koi change hua ho, toh yeh usay download kar ke aapke computer mein merge kar deta hai.
