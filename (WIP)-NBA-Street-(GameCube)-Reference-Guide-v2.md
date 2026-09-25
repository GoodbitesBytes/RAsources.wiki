# NBA Street (GameCube) Reference Guide

## Game Information

| Game | Region | Type | RA Hash |
| :--- | :---: | :---: | :--- |
| NBA Street | USA | <img width="69" height="10" alt="redump" src="https://github.com/user-attachments/assets/836316c5-9a8a-4584-b99a-c4a6691f8d97" /> | `4bc25bfc8b6e80858170e9fee09a391f` |

---

## Teams

### Memory Addresses

| Address | Type | Description |
| :--- | :---: | :--- |
| `0x0029cdb2` | 8-bit | Right Team selected |
| `0x0029cdb3` | 8-bit | Left Team selected |

### Team IDs

| Icon | Team | Hex ID |
| :---: | :--- | :---: |
| <img width="64" height="64" alt="team atlanta 64x64" src="https://github.com/user-attachments/assets/a78de331-619e-4499-bce7-11669429f28e" /> | Atlanta Hawks | `0x00` |
| <img width="64" height="64" alt="team bosston 64" src="https://github.com/user-attachments/assets/e076e199-f923-4ccc-9863-afe5f0951f00" /> | Boston Celtics | `0x01` |

<br>

---

## Mode

### Memory Address

| Address | Type | Description |
| :--- | :---: | :--- |
| `0x0029cda4` | 32-bit BE | Mode |

### Mode Values

| Hex ID | Mode |
| :---: | :--- |
| `0x00` | Intro and Loading |
| `0x01` | Demo |
| `0x02` | City Circuit |
| `0x03` | Hold the Court |
| `0x04` | Street School |
| `0xff` | Misc. Loading |

<br>

---

## Characters

### Memory Addresses

| Address | Type | Description |
| :--- | :---: | :--- |
| `0x0029cda6` | 16-bit BE | Right Team Character ID — Slot 1 |
| `0x0029cdaa` | 16-bit BE | Right Team Character ID — Slot 2 |
| `0x0029cda8` | 16-bit BE | Right Team Character ID — Slot 3 |
| `0x0029cdac` | 16-bit BE | Left Team Character ID — Slot 1 |
| `0x0029cdae` | 16-bit BE | Left Team Character ID — Slot 2 |
| `0x0029cdb0` | 16-bit BE | Left Team Character ID — Slot 3 |
| `0x002abe7e` | 16-bit BE | Current Team Character 1 ID |

### Character IDs

| Team Icon | Team | Pic | Name | Height | Weight | Hex ID |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: |
| <img width="64" height="64" alt="team atlanta 64x64" src="https://github.com/user-attachments/assets/515782f6-8c6f-4a2e-a2a8-e4eea83dc7a5" /> | Atlanta Hawks | <img width="64" height="64" alt="player shareef abdur-rahim 64x64" src="https://github.com/user-attachments/assets/e4265d51-7462-48a0-9ada-b155f9c13261" /> | Shareef Abdur-Rahim | 6'9" | 230 lbs | `0x00` |
| <img width="64" height="64" alt="team atlanta 64x64" src="https://github.com/user-attachments/assets/515782f6-8c6f-4a2e-a2a8-e4eea83dc7a5" /> | Atlanta Hawks | <img width="64" height="64" alt="player theo ratliff 64" src="https://github.com/user-attachments/assets/fe850c0f-630b-4b50-a8b3-f678d58e84d7" /> | Theo Ratliff | 6'10" | 225 lbs | `0x01` |
| <img width="64" height="64" alt="team atlanta 64x64" src="https://github.com/user-attachments/assets/515782f6-8c6f-4a2e-a2a8-e4eea83dc7a5" /> | Atlanta Hawks | <img width="64" height="64" alt="player jason terry 64" src="https://github.com/user-attachments/assets/e0700d33-c327-4053-b1f5-0d4beff3e42a" /> | Jason Terry | 6'2" | 176 lbs | `0x02` |
| <img width="64" height="64" alt="team atlanta 64x64" src="https://github.com/user-attachments/assets/515782f6-8c6f-4a2e-a2a8-e4eea83dc7a5" /> | Atlanta Hawks | <img width="64" height="64" alt="player toni kukoc" src="https://github.com/user-attachments/assets/e886bf1b-2e94-4c09-aa23-90507299d23a" /> | Toni Kukoc | 6'11" | 235 lbs | `0x03` |
| <img width="64" height="64" alt="team atlanta 64x64" src="https://github.com/user-attachments/assets/515782f6-8c6f-4a2e-a2a8-e4eea83dc7a5" /> | Atlanta Hawks | <img width="64" height="64" alt="player alan henderson" src="https://github.com/user-attachments/assets/72af42cd-af8e-401a-b83e-a812a594044d" /> | Alan Henderson | 6'9" | 235 lbs | `0x04` |
| <img width="64" height="64" alt="team bosston 64" src="https://github.com/user-attachments/assets/a92d2e2b-acc8-4a91-8990-e0630e0d92da" /> | Boston Celtics | <img width="64" height="64" alt="player paul pierce" src="https://github.com/user-attachments/assets/3915cfcf-d343-4cb2-b4f7-08a34217c8e2" /> | Paul Pierce | 6'6" | 230 lbs | `0x05` |