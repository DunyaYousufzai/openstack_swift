# OpenStack Swift (SAIO)

OpenStack Swift (an object storage system), run as **SAIO**, "Swift All In One".


## The big idea

Companies like Dropbox or iCloud store our files on many computers, not one. If one hard disk breaks, our file is still safe because copies exist elsewhere.

OpenStack Swift is free software that does exactly this: we give it files ("objects"), and it spreads several copies (usually 3) across many disks and servers. If a copy is lost, Swift notices and makes a new one automatically.

## The problem

A real Swift system needs many servers, if we don't have.

## The trick: SAIO = "Swift All In One"

We can run the whole system on one computer. It pretends to be many servers:

- One "front door" server called the **proxy**
- Four fake storage nodes
- ~70 small helper programs that check, repair, and copy data

## The second trick: VM = Virtual Machine

We don't install this directly on our laptop. We create a **"computer inside our computer"** running Linux, and install Swift there.

If something breaks, we delete it and start over.



---
***Author:** *Dunya Yousufzai*

**Project:** *OpenStack Swift — SAIO*