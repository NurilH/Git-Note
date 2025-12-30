# Git Cheat Sheet (Praktis)

Ringkasan perintah Git dasar dan contoh singkat untuk workflow harian.

## Perintah Dasar

- Clone:
  git clone https://repo.url/project.git

- Init:
  git init

- Status:
  git status

- Add:
  git add file.txt
  git add .

- Commit:
  git commit -m "pesan singkat"

- Amend commit:
  git commit --amend

- Log (ringkas, grafis):
  git log --oneline --graph --decorate

- Diff:
  git diff
  git diff --staged

- Branch: lihat / buat
  git branch
  git branch feature-x

- Switch / Checkout:
  git switch feature-x
  git switch -c feature-y

- Merge:
  git merge feature-x

- Rebase:
  git rebase main

- Fetch:
  git fetch origin

- Pull (fetch+merge) / Pull rebase:
  git pull
  git pull --rebase

- Push:
  git push origin feature-x
  git push -u origin feature-x

- Remote:
  git remote -v
  git remote add origin https://repo.url/project.git

- Stash:
  git stash
  git stash pop

- Reset (hati-hati):
  git reset --soft HEAD~1
  git reset --hard HEAD~1

- Revert:
  git revert <commit>

- Cherry-pick:
  git cherry-pick <commit>

- Tag:
  git tag -a v1.0 -m "release 1.0"
  git push origin v1.0

- Blame:
  git blame file.txt

- Reflog (penyelamat):
  git reflog

## Quick Workflow (praktis)

1. Clone:
   git clone <url>
2. Buat feature branch:
   git switch -c feature-x
3. Kerja & commit:
   git add .
   git commit -m "feat: ..."
4. Push branch & buka PR:
   git push -u origin feature-x
5. Sinkron ke main sebelum merge:
   git fetch origin
   git switch feature-x
   git rebase origin/main   # atau git merge origin/main
6. Selesaikan konflik, lalu:
   git push --force-with-lease   # hanya jika rebase
7. Setelah PR merge:
   git switch main
   git pull

## Tips Singkat

- Gunakan `git pull --rebase` untuk history lebih rapi pada feature branch.
- Setelah rebase, gunakan `git push --force-with-lease` (lebih aman dari --force).
- `git reflog` dan `git reset --hard <sha>` membantu memulihkan commit.
- Hindari `--hard` kecuali yakin, dan selalu cek `git status`.

## Contoh Konflik & Penyelesaian (rebase)

1. git rebase origin/main
2. Jika conflict, edit file, kemudian:
   git add <file>
   git rebase --continue
3. Jika ingin membatalkan rebase:
   git rebase --abort

## Perintah Berguna Lainnya

- Cari commit yang spesifik:
  git log --grep="kata-kunci"
- Menampilkan perubahan satu file sejak commit tertentu:
  git log -p -- file.txt

---
File ini dibuat otomatis. Mau saya konversi jadi PDF atau taruh di folder `docs/`?
