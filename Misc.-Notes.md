Upstream (standalone)
https://www.kmonos.net/lib/xacrett.en.html

Upstream (DLL)
https://web.archive.org/web/20241217154422/http://hp.vector.co.jp/authors/VA030681/App/XacRett.htm

downstream of XacRett.dll (not widely public) (Entry "2008/11/09 09:15:20")
https://megalodon.jp/2009-0305-0123-43/moviefile.jp/~xsloader/wfb1234/index.php?begin::entry=1&end::entry=1000&num=1000&view_c=Blog::LatestEntry.html

| Functions\Version        | XacRett-Original | XacRett.dll | XacRettH(non public binary for now)               | Our XacRett.dll                                                             |
| ------------------------ | ---------------- | ----------- | ------------------------------------------------- | --------------------------------------------------------------------------- |
| Basic functions          | o                | o           | o                                                 | o                                                                           |
| Zip::Deflate64           | o                | o           | -                                                 | o                                                                           |
| Zip::BZip2               | -                | o           | -                                                 | o                                                                           |
| Zip::DCLImplode/PPMd(i1) | -                | o           | o                                                 | o                                                                           |
| Zip::LZMA                | -                | -           | -                                                 | o                                                                           |
| Zip::JPEG/WavPack        | -                | -           | -                                                 | -                                                                           |
| Zip-AES(WinZip/PKZip)    | -                | -           | -                                                 | o                                                                           |
| Zip-Zip64/Zip8           | -                | -           | -                                                 | (Partial)                                                                   |
| Rar::rarv3               | -                | o           | o                                                 | o                                                                           |
| Belon (header check)     | -                | -           | o                                                 | o                                                                           |
| Lzh(Pma)::-lhx-/-pm2-    | -                | -           | o                                                 | o (via lhasa)                                                               |
| Lzh::-lx1-               | -                | -           | -                                                 | o (via lhasa)                                                               |
| 7z                       | -                | -           | (o)(source code lost --;)                         | o                                                                           |
| BriefLZ                  | -                | o           | o                                                 | o                                                                           |
| Jcalg1                   | -                | o           | o                                                 | o                                                                           |
| aPLib                    | -                | o           | o                                                 | o                                                                           |
| iso/alz/lzx/Neo_Ask      | -                | o           | -                                                 | o (Neo_Ask prasing / unpacking hardened, but no actual archive for testing) |
| Sqx::SQX1                | -                | o           | (o)(can't find format info, source code lost --;) | o                                                                           |
| Sqx::SQX2/Ace::acev2     | -                | -           | -                                                 | o                                                                           |
| tar.lzma                 | -                | -           | -                                                 | o                                                                           |
| DGCA                     | -                | -           | -                                                 | o                                                                           |
| ASD (0.2.0)              | -                | -           | -                                                 | o                                                                           |
| ALZ (8.0)                | -                | -           | -                                                 | o                                                                           |
| EGG                      | -                | -           | -                                                 | o                                                                           |
| JAM (Aug/96)             | -                | -           | -                                                 | o                                                                           |

# upstream sources.txt

```
2002/02/27
☆ XacRett Source Pack
☆ 　by K.INABA( mail@kinaba.cjb.net )( http://kinaba.cjb.net )


１．はじめに
￣￣￣￣￣￣
　　XacRett #47 のソースです。ただし外部のstaticライブラリに
　依存する部分（yz1/cab/gca）は含みません

　　XacRett及びそのソースを使用もしくは使用できなかったことによる損害に
　対する責任は負いかねます。各自の責任において使用してください。


２．コンパイル方法
￣￣￣￣￣￣￣￣￣
　a) Visual C++ 6.0 の場合

　　　XacRett.dsw を立ち上げ、ビルドすればよいです。

　b) Borland C++ Compiler 5.5x (supplement pack必須)

　　　簡易バッチを用意してあります。XacRettのソース群がある
　　　ディレクトリにてDOSプロンプトで
　　　　bccbuild
　　　と入力して下さい。makefileを作るのが面倒だったので手抜きです。


３．ライブラリ追加方法
￣￣￣￣￣￣￣￣￣￣￣
　VC++の場合のみ。

　・GCASDK 0.9x
　　　needlib.lzh から GcaTool.cpp/h を取り出しプロジェクトに追加。
　　　GcaSDK フォルダを作りその中に GcaSDK.h, GcaSDK.lib を置く。
　　　XacRett.cpp 内のコメントアウト二カ所を外す。

　・YZ32*.LIB 1.05
　　　needlib.lzh から Yz1Tool.cpp/h を取り出しプロジェクトに追加。
　　　yz32lib フォルダを作りその中に yz32lib.h, yz32_vc42m.lib を置く。
　　　XacRett.cpp 内のコメントアウト二カ所を外す。

　・CabinetSDK
　　　needlib.lzh から CabTool.cpp/h を取り出しプロジェクトに追加。
　　　fdi フォルダを作りその中に fdi.h, fdi.lib を置く。
　　　XacRett.cpp 内のコメントアウト二カ所を外す。

　・ZData
　　　needlib.lzh から IsTool.cpp/h を取り出しプロジェクトに追加。
　　　ZData フォルダを作りその中に zdatas.h, zdata.lib を置く。
　　　XacRett.cpp 内のコメントアウト二カ所を外す。
　　　プロジェクトの設定で、ZData/zdata.libをリンクするようにする。


４．著作権・利用条件
￣￣￣￣￣￣￣￣￣￣
　　どのソースに関しても、大なり小なり K.INABA によって改悪されて
　います。もっと安定したものが必要な方は、各ヘッダーファイルに元URLを
　記載しておきましたので、そちらを参照して下さい。

　　「K.INABA が自分で書いた部分」については、再利用に条件は一切
　ありません。ソースの一部、全部を商用、非商用など目的にかかわりなく
　他のプログラムで自由に使用できます。（日本の法律では厳密には不可の
　ようではありますが、）著作権が放棄された、いわゆるパブリック・
　ドメイン・ソフトウェアと考えて扱って下さって結構です。

　　ただし、元のソースがあるものについては、必ずそちらの再利用条件に
　従って下さい。詳しくは以下で述べるとおりです。


５．各ルーチンについての詳細
￣￣￣￣￣￣￣￣￣￣￣￣￣￣
　　以下は、私がメモ程度に記したものです。
　私の理解が間違っているかも知れませんので、利用される場合には一応必ず
　ご自身で確認しておいて下さい。間違いを見つけたら、ついでに御指摘
　いただけると幸いです。

　参照した元ソースについては、その URL を各ヘッダーに
　記載してあります。詳しくはそちらをご覧下さい。

　なお、下に示したルーチン以外は K.INABA が一から自前で書いて
　います。つまり、再利用等は完全に自由です。

　☆ 再利用に特に条件無しと思われるソースなどを元にしているもの

　　・arc         ( CArcTool )
　　・asd         ( CAsdTool )
　　・unace       ( CAceTool )
　　・arg         ( CArgTool )
　　・Belon       ( CBelTool )
　　・ish for unix( CIshTool )
　　・freeze      ( CFrzTool )
　　・lha for unix( CLzhDecoder2 )
　　・WIN32API    ( CMSCompressTool )
　　・uncompact   ( CCompactCTool )
　　・unpack      ( complib )
　　・tar32.dll   ( complib )
　　・zoo         ( CZooTool / CLzhDecoder2 )
　　・macunpack   ( CCptTool / CPitTool )
　　・quakePAK Far plug-in ( CQPakTool )
　　・i6comp,i5comp        ( CIsTool )

　☆ 再利用に条件のつくソースなどを元にしているもの

　　・unarj( CArjTool )
　　　> ARJ 展開/Listing 以外への応用は禁止
　　　> Documentやソースから ARJ Software, Inc. の名前を消してはならない

　　・libbzip2( libbzip2/* )
　　　> ＢＳＤ風なライセンスです。
　　　> bzlib.h の頭にある文面を残さなくてはならない…etc

　　・zlib( zlib/* )
　　　> ＢＳＤ風なライセンスです。
　　　> zlib.h の頭にある文面を残さなくてはならない…etc

　　・unimp( CImpTool )
　　　> IMP 展開/Listing 以外への応用は禁止

　　・unrar( CRarTool )
　　　> RAR 展開/Listing 以外への応用は禁止

　　・info-unzip( CZipTool )
　　　> unzip.h の頭にある文面を残さなくてはならない…etc

　　・splint( CSplTool )
　　　> 商用以外なら自由

　　・defish( CFishTool )
　　　> メールで連絡しないといけないみたい。
　　　> その連絡先が不明なので、私は無断で使ってしまってます。^^;

　　・dzip( CDzTool )
　　　> ＢＳＤ風なライセンスです。
　　　> dztool.h の頭にある文面を残さなくてはならない…etc


６．CTool::common_buf
￣￣￣￣￣￣￣￣￣￣￣
　　XacRettのソースを再利用する際に一番注意が必要そうな点です。
　# こんなのをそのまま再利用するよりは、元ソースを自分で
　# 移植する方がよっぽどマシだと思いますが…。(笑)

　　だいたい基本的には C○○Tool をコピーして kiutil::関数 を
　適当に持ってくれば済むんですが、一つ注意しなくてはならない物が。
　スパゲッティ化の原因である CTool::common_buf。

　XacRett #33 までは各ルーチンは 99.9% 独立な状態にしておいたんですが、
　それだと実はあまりにも無駄にメモリを食い過ぎたりファイルアクセスし過ぎ
　たりするので、その辺共有することにしました。その結果が common_buf です。
　かなり失敗だったかも。(^^;;

　一応この変数の変遷を追っておきました。

　１．まず WinMain 内で CTool::AllocWorkSpace() が呼ばれ、メモリが
　　XACR_BUFSIZE バイト( Rar で 1MB 必要なので、現状では 1MB )確保される。

　２．次に、対応ルーチン決定時に使われます。DoFile() 内で
　　ドロップされたファイルの先頭 XACR_BUFSIZE バイトを common_buf にロード。

　３．この状態で、各ルーチンの Check 関数を呼び出します。
　　各ルーチンはヘッダ照合用に common_buf を参照できます。
　　ただし common_buf の書き換えは禁止。

　４．次には、展開の作業用バッファとして使われます。
　　展開処理をするルーチンは自由にこのバッファを利用します。

　５．ドロップされた複数のファイルを処理しきるまで２～４を繰り返し。

　６．最後に CTool::FreeWorkSpace() で解放。
```

# About adding UHARC unpacking code cleanly

Here are the numbers, using the tree's own clean-room precedents (DGC, BSA, CAB-LZX/Quantum, 7z, EGG, AceBlock were all written in-tree from format notes, with the recon's unpacker used only as an oracle).

## What the tree's clean-room engines actually cost

| Engine | Lines | What it was |
| --- | --- | --- |
| DgcDecode + Crypt + Dgd | 1,825 | chunk-tree container + cipher |
| BsaDecode + BsaCodec | 2,060 | container + 3 LZ/PPM codecs |
| SevenZDecode + Core | 1,764 | container parser over vendored cores |
| EggDecode + Azo + Crypt | 2,775 | container + 5 block methods |
| CabDecode / CabLzx / CabQuantum | 615 / 629 / 412 | one method each |
| AceBlock | 1,720 | full Huffman/LZ77 + 4 filters |
| Provider glue (Tool + Open) | ~100 + ~70 | per format |

Pattern: **2,000–2,800 lines** is what a full format (container + codecs) costs when the format is *understood* — i.e., the notes describe the algorithm and the code just implements it.

## UHARC clean-room estimate by layer

| Layer | Clean-room est. | Basis |
| --- | --- | --- |
| 4 containers (headers, ciphers, CRC chains, table decode, directory) | ~900 | FORMAT.md documents this completely, with worked examples — genuinely DGC-like |
| Splitter + per-file CRC + filter gating | ~300 | well understood |
| EXE post-filter (0.2 simple + 0.3/0.4/0.6 MTF+reloc) | ~300 | described in FORMAT.md §6.4 |
| Table ciphers (0.2 + 0.3/0.4/0.6) | ~150 | fully spelled out §6.2–6.3 |
| Provider glue (UhaTool + OpenUha) | ~250 | house pattern |
| Cores 0–3 (STORE/RLE, LZW×2, ALZ/PPM×4 versions) | ~1,800 | structured models; medium-high confidence |
| Core 5 ×3 (PPM2/LZW) | ~1,500–2,500 | medium confidence |
| **Core 4 ×3 (LZP+PPM) code** | **~1,500–3,000** | **low confidence — see below** |
| DGROUP data tables (0.3 ~54 KB, 0.4 ~72 KB, 0.6 inline) | ~9,000–9,500 lines | static data, carries over 1:1 in any implementation |
| **Total** | **≈ 16,000–19,000 lines** |  |

So the headline: **full clean-room ≈ 17k lines, not 58k** — the transcription's 10k-line register-emulation style (e_eax/e_ebx VM, jump labels) collapses maybe 5:1 *if* the models reconstruct cleanly. For comparison, full vendoring is ~58k lines; a hybrid (clean-room container, vendor decoder layer) is ~55k.

## The caveat that matters more than the line count

The core 4/5 estimate is the weak number. The recon author transcribed those cores statement-by-statement **because the algorithm was never understood at the model level** — the README's own core-4 notes say "compare against the native decoder from the first divergent output byte," and the bugs they found (inverted `jb`, `0` vs `0xC8` table values, a precedence trap, an off-by-one init fill, an MSVC6 miscompile) are exactly the kind you only catch with a byte-exact oracle. A clean-room core 4 producing 99%-correct output is worse than nothing by house rules. So for cores 4/5 the real cost is a re-derivation project measured in divergence-hunting time, and the line estimate could be off by 2× either way once reality arrives. Every other clean-room engine in this tree started from notes that already contained the algorithm; here the cores' only "notes" are the transcription itself.

## My read

- **Full vendor (58k):** zero correctness risk, sources are pure ASCII, MSVC6-proven. Cost is just tree bulk + 25 dsp/makefile entries.
- **Full clean-room (~17k):** half the lines, but you'd be re-running the reverse engineering on cores 4/5 — the two cores that carry every real-world UHARC archive (D3X.UHA is method 34; `-m3` defaults land in core 5).
- **Hybrid (~55k):** the honest optimum. Write the ~2k container/provider layer clean-room (it *must* be rewritten anyway for `pathMake`/`-p`/`-j`/listing — the recon's `fopen`/`mkdir` sites are exactly the friction points), and vendor only the 16 decoder files (~53.1k), which are pure algorithm code: callback-driven, per-instance state, no file I/O, no paths, no globals — nothing in them touches a house pattern.

If the goal is minimizing *vendored* bytes rather than total lines, the hybrid still vendors the decoder layer — there's no third option that avoids it without re-deriving cores 4/5. If you tell me what's driving the aversion (tree bulk, license/provenance optics, or the VC4/x64 surface), I can tune the split further — e.g. a 0.6-only variant vendors ~48k of the 53k and skips the 0.3/0.4 cores, but that costs you the cross-version corpus.
