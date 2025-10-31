# grub-default-kernel
This repository explains how to edit the default boot kernel in grub. 
This is helpful if grub loads an operating system kernel that differs from the one you wanted.

## Guide: Change the default kernel in grub

<details>
  <summary>1. Locate the current grub default and your desired kernel version</summary>

- The grub startup menu appears on boot and should like this (`Linux` is a placeholder for your actual OS): 
```
 ______________________________
| Linux                        |
| Advanced options for Linux   | 
| Memory test                  | 
| Memory test serial console   |
| Linux_2                      | 
| Advanced options for Linux_2 |
|______________________________|
```

- Now, locate your operating sytem you want to change the default kernel for and write down its position using this schema:
  - If you want to change the kernel of one of `Linux`' versions, write down number `1` for later use
  - If you want to change the kernel of one of `Linux_2`'s versions, write down number `5` for later use
  - **Remember this number as** `x`
```
     ______________________________
[0] | Linux                        |
[1] | Advanced options for Linux   | 
[2] | Memory test                  | 
[3] | Memory test serial console   |
[4] | Linux_2                      | 
[5] | Advanced options for Linux_2 |
    |______________________________|
```

---

- When you select the `Advanced options for Linux` and hit `ENTER`, you should see a list like this:
```
 _________________________________________________
| Linux, kernel 2.6.22-10-generic                 |
| Linux, kernel 2.6.22-10-generic (recovery mode) | 
| Linux, kernel 2.6.20-10-generic                 |
| Linux, kernel 2.6.20-10-generic (recovery mode) | 
|_________________________________________________|
```

- Now, locate your desired kernel version and write down its position using this schema:
  - If you want `Linux, kernel 2.6.20-10-generic` to be the default kernel, write down number `2` for later use
  - **Remember this number as** `y`
```
     _________________________________________________
[0] | Linux, kernel 2.6.22-10-generic                 |
[1] | Linux, kernel 2.6.22-10-generic (recovery mode) | 
[2] | Linux, kernel 2.6.20-10-generic                 |
[3] | Linux, kernel 2.6.20-10-generic (recovery mode) | 
    |_________________________________________________|
```

</details>

---

<details>
  <summary>2. Change the default grub kernel</summary>

- Boot into any kernel version of your linux operating system

- Open the grub configuration file in the terminal with the following command:
```
sudo nano /etc/default/grub
```

- Search for the entry `GRUB_DEFAULT="x"`, where x represents the current default kernel version

- Now, go to this line and change the `GRUB_DEFAULT="x"` entry according to the numbers you wrote down earlier:
```
GRUB_DEFAULT="x>y"
```

<details>
  <summary>Click here for more help</summary>
  
`x` refers to the number you wrote down first, for example:
```
     ______________________________
[0] | Linux                        |
[1] | Advanced options for Linux   | <--<--<--
[2] | Memory test                  | 
[3] | Memory test serial console   |
[4] | Linux_2                      | 
[5] | Advanced options for Linux_2 |
    |______________________________|
```

`y` refers to the number you wrote down second, for example:
```
     _________________________________________________
[0] | Linux, kernel 2.6.22-10-generic                 |<--<--<--
[1] | Linux, kernel 2.6.22-10-generic (recovery mode) | 
[2] | Linux, kernel 2.6.20-10-generic                 |
[3] | Linux, kernel 2.6.20-10-generic (recovery mode) | 
    |_________________________________________________|
```

In the example shown above, the entry in `/etc/default/grub` would be:
- `x` = 1
- `y` = 0
  
```
GRUB_DEFAULT="1>0"
```

</details>

- To save and exit the `/etc/default/grub` file, press `CTRL` + `X` and hit `ENTER`, when asked for the filename, press `Y` (Yes)

- To make the changes take effect, run the following commands:
```
sudo update-grub
```

🚀 Congratulations, you're done changing the default kernel in grub. Reboot the system now.

</details>
