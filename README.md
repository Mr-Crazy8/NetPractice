# NetPractice

Ten small broken networks, repaired by choosing the right IP addresses, masks and routes. It is a project from 1337, the 42 school in Morocco.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/packet-dark.svg"><img src="assets/packet-light.svg" width="100%" alt="Level 7: a packet goes from the dev computer through the tech and adm routers to the accounting computer, and the answer comes back."></picture>

This is my level 7. Each colour is one network, and a router has one address in each network it joins. The packet has to arrive, and the answer has to find its way back too.

## The ten levels

Each file holds my answers for one level. All of them pass, with 31 connections in total.

| Level | What has to work |
| :-- | :-- |
| [1](level1.json) | Two pairs of computers, each pair on the same network |
| [2](level2.json) | The same, but now the masks matter too |
| [3](level3.json) | Three computers on one switch |
| [4](level4.json) | A switch and a router that already has two other networks |
| [5](level5.json) | Two networks joined by one router |
| [6](level6.json) | A computer that reaches the internet, and gets an answer |
| [7](level7.json) | Two routers in a row, with three networks |
| [8](level8.json) | Two computers, two routers and the internet |
| [9](level9.json) | Four computers, a switch, two routers and the internet |
| [10](level10.json) | The same size, with every computer inside one block of 256 addresses |

## How to read a file

This is a part of `level7.json`:

```json
{
  "routes": {
    "Ar1": { "route": "0.0.0.0/0", "gate": "99.198.14.1" }
  },
  "ifs": {
    "A1": { "ip": "99.198.14.2", "mask": "255.255.255.128" }
  }
}
```

- **`ifs`** are the network interfaces. `A1` is the first one of computer A.
- **`routes`** say where to send a packet for another network. `0.0.0.0/0` means "everything else", and `gate` is the next router.
- An empty `{}` means the level had already filled that part in.

## Try it

You need the NetPractice page that 42 gives with the project. In its folder, run:

```sh
./run.sh
```

It opens in your browser. Type the login `anel-men`, because the page makes the addresses from the login. Then copy the values from a file into the boxes and press **Check again**.

## What I used to solve them

- **Same network or not:** the mask says which part of the address is the network. `255.255.255.128`, also written `/25`, cuts 256 addresses into two halves of 128.
- **Two addresses are taken:** the first one names the network and the last one reaches everyone, so no computer can use them.
- **The next stop must be close:** a gateway has to be on the same network as the machine that uses it.
- **No overlaps:** if two networks of one router share addresses, it does not know which way to send the packet.
- **The way back counts:** the other side needs a route too, or the answer is lost.

Made by [Anas El Mendili](https://github.com/Mr-Crazy8).
