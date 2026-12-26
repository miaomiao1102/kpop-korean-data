# kpop-korean-data

Kpop歌词学韩语 — 云端词库与歌曲核心词语境义数据（静态 JSON 分片，CDN 秒开）。

## 内容
- `words/shard-00..31.json`：20000 词条固定解析，按 `fnv1a32(utf8(lemma)) % 32` 分片，查词只拉一片（约 0.5MB，gzip 约 70KB）。
- `words/index.json`：词条索引与来源说明。
- `songs/index.json`：10000 首歌曲索引（id/title/artist/batch）。
- `songs/shard-00..19.json`：每片 500 首核心词语境义，`shard = floor((batch-1)/5)`。
- `manifest.json`：分片清单与大小。

## 前端用法
```js
const BASE = 'https://cdn.jsdelivr.net/gh/miaomiao1102/kpop-korean-data@main';
function wordShard(lemma){let h=0x811c9dc5;for(const b of new TextEncoder().encode(lemma)){h^=b;h=Math.imul(h,0x01000193)>>>0}return h%32}
const shard = await (await fetch(`${BASE}/words/shard-${String(wordShard('사랑')).padStart(2,'0')}.json`)).json();
const entry = shard['사랑'];
```

## 说明与来源
- 歌曲 `key_words` 为按歌曲主题选的核心词语境义，未存整行歌词原文、未逐词核对歌词出现位置（status: key_words_done_full_lines_pending），正式版接歌词源后按行核对。
- 词条来源：국립국어원 한국어 학습용 어휘 목록 (KOGL Type 1) 与 Wiktionary (CC BY-SA 4.0, Wiktionary contributors) 经 anusoft/konjac-dictionaries；中文释义/例句/搭配为本项目生成。TOPIK 等级为约数。
