# llama.cpp fork for GigaChat4 support

This fork merges pull request [#32767](https://github.com/ggml-org/llama.cpp/pull/32767) into the master branch of llama.cpp (commit [#56354d9](https://github.com/ggml-org/llama.cpp/tree/56354d960f6da37d0de1d52f3cc5254b24298423)), including merge conflict fixes.

## Compilation

A Windows x64 build for CUDA 13.5 is available in the [Releases](https://github.com/FriskyFennecFox/llama.cpp-GigaChat4/releases). For Linux and/or CUDA 12.x, Vulkan, etc, please refer to [Build llama.cpp locally](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md).

## Benchmark results

Running `llama-bench.exe` on a system with **RTX 3060 12GB & 48GB DDR4 RAM**,

```
llama-bench.exe --model "F:\GigaChat4-37B-A4B-base-Q6_K.gguf" --threads 5 -fitt 1024 -fitc 32768 -d 0,8192,16384 --main-gpu 0 --cache-type-k q8_0 --cache-type-v q8_0 --flash-attn on
```

Returns the following results,

```
| model                          |       size |     params | backend    | ngl | threads | type_k | type_v |  fa |       fitt |        fitc |            test |                  t/s |
| ------------------------------ | ---------: | ---------: | ---------- | --: | ------: | -----: | -----: | --: | ---------: | ----------: | --------------: | -------------------: |
| gigachat4 37B.A4B Q6_K         |  29.27 GiB |    37.60 B | CUDA       |  -1 |       5 |   q8_0 |   q8_0 |   1 |       1024 |       32768 |           pp512 |       265.63 ± 30.97 |
| gigachat4 37B.A4B Q6_K         |  29.27 GiB |    37.60 B | CUDA       |  -1 |       5 |   q8_0 |   q8_0 |   1 |       1024 |       32768 |           tg128 |         22.74 ± 1.55 |
| gigachat4 37B.A4B Q6_K         |  29.27 GiB |    37.60 B | CUDA       |  -1 |       5 |   q8_0 |   q8_0 |   1 |       1024 |       32768 |   pp512 @ d8192 |       288.90 ± 11.14 |
| gigachat4 37B.A4B Q6_K         |  29.27 GiB |    37.60 B | CUDA       |  -1 |       5 |   q8_0 |   q8_0 |   1 |       1024 |       32768 |   tg128 @ d8192 |         22.69 ± 1.64 |
| gigachat4 37B.A4B Q6_K         |  29.27 GiB |    37.60 B | CUDA       |  -1 |       5 |   q8_0 |   q8_0 |   1 |       1024 |       32768 |  pp512 @ d16384 |        276.71 ± 3.95 |
| gigachat4 37B.A4B Q6_K         |  29.27 GiB |    37.60 B | CUDA       |  -1 |       5 |   q8_0 |   q8_0 |   1 |       1024 |       32768 |  tg128 @ d16384 |         22.34 ± 1.60 |
```

## Example output

Model: `GigaChat4-37B-A4B-base-Q6_K.gguf` from [Xylolabs/GigaChat4-37B-A4B-base-GGUF](https://huggingface.co/Xylolabs/GigaChat4-37B-A4B-base-GGUF).

Samplers:

- Temperature: 0.7
- Top P: 0.95
- Top K: 40
- Repetition Penalty: 1.1
- Repetition Penalty Range: 256

Input,

```
Once upon a time,
```

Output 1,

```
40 years ago in fact, there was a movie called “Escape from New York”. The gist of it was that Manhattan Island had been turned into an open-air prison. Prisoners were not allowed to leave once they had entered the city. It would be nice if California could take a page out of this d
```

Output 2,

```
15 years ago when I was but a young lad of 20, my friends and I wanted to make an RPG. We had no idea how hard it was going to be, or even what we were doing. The first question was "how do we start?" Well, the game has been out for nearly
```

Output 3,

```
40 percent of Americans did not own cell phones. Today, that number is less than one in five.

The percentage of individuals who do not have a landline telephone has also dropped considerably since the early 2000s, when almost half of households were without such devices. As more and more people
```

## Footnote

The code merge has been done exclusively by an LLM (Gemini 4 Neon). The result was verified on a Windows system exclusively for GigaChat4-37B-A4B, the bigger variant and the other models llama.cpp supports weren't verified. This build is for people who want to experiment with the GigaChat 4 series of models before the support is officially merged into the mainline llama.cpp.
