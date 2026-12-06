# Permission and origin

Status: **written evidence pending** (see "Permission" below).

## Origin

- Upstream: `ChetasLua/don-film` on GitHub, <https://github.com/ChetasLua/don-film>.
- Commit: `ce359eb2b66c11922188848b28f6915de12a2c89` (`ce359eb`), "DON! One Piece fan film in pure code", authored 2026-11-25. It is upstream's only commit.
- Taken: 2026-12-06, as a GitHub fork into `evilelfza/don-film`. The fork's `main` is that commit, unchanged.
- Upstream carries no license file, and GitHub reports no license for either repository.

## Credit

Everything in the upstream commit is the work of its author, **ChetasLua**. That is the only name the repository gives. The code, the drawings, the song and its words are theirs.

The commit message ends with the trailer `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`: the author records AI assistance in writing it.

## Permission

Written evidence pending.

Elf, the owner of `evilelfza`, said in chat on 2026-12-06 that he had asked the upstream owner. His words, exactly as he wrote them:

> ผมถามเจ้าของแล้ว ใช้ได้เต็มที่ เอามาเป็นของเราได้เลย

English gloss of the same sentence (for reading only; the Thai above is the record): "I asked the owner already. It can be used in full. We can take it as our own."

Not recorded yet:

- The owner's own words, and where and when they were given.
- Any condition the owner attached, such as credit or non-commercial use. None is recorded here. Do not read that as "there are none".
- A license, named by the owner or chosen by Elf. Until Elf decides, this repository carries no license file.

## What the permission covers, and what it does not

The permission is about the upstream author's work: the code in this repository.

*One Piece* itself is not the author's to permit. The upstream README says:

> Unofficial, non-commercial fan work. *One Piece* and its characters are by Eiichiro Oda; this project is not made or endorsed by the author or the rights holders. The song, its words and all drawings here are original code.

The characters, their names and designs, and the story belong to their rights holders. [docs/ENGINE-MAP.md](docs/ENGINE-MAP.md) separates the parts of the code that are a general drawing and sound engine from the parts that exist only for *One Piece*.

The direction given for this repository on 2026-12-06 is to build our own designs on this workflow and not to use the *One Piece* characters, song or story. Section 10 of the engine map says what that means for the code.

Two modules open with the words "(fan art)": `chars/zoro.py` and `chars/sanji.py`. The repository says nothing more about what that refers to.
