アニメーションのプリセットを定義するための基底リソースです。

<br />

## 目次

**[派生](#派生)**

**[プロパティ](#プロパティ)**

* [`name`](#name) <sup>**export**</sup>
* [`delay`](#delay) <sup>**export**</sup>
* [`process`](#process) <sup>**export**</sup>

<br />

## 派生

以下のクラスは `MotionPreset` から派生しています。

* [`SpringMotionPreset`](./springmotionpreset-リソース)
* [`GlideMotionPreset`](./glidemotionpreset-リソース)
* [`TweenMotionPreset`](./tweenmotionpreset-リソース)
* [`CancelMotionPreset`](./cancelmotionpreset-リソース)

<br />

## プロパティ

`MotionPreset` は以下のプロパティを公開します。

<br />

### `name`
<sup>`: String`</sup> <sup>**export**</sup>

プリセット名。

> [!TIP]
> 以下のメソッドから指定されるプリセット名です。
>
> * [`SpringMotionExpression.preset`](./springmotionexpression-クラス#preset)
> * [`GlideMotionExpression.preset`](./glidemotionexpression-クラス#preset)
> * [`TweenMotionExpression.preset`](./tweenmotionexpression-クラス#preset)
> * [`CancelMotionExpression.preset`](./cancelmotionexpression-クラス#preset)

<br />

### `delay`
<sup>`: float`</sup> <sup>**export**</sup>

アニメーションを開始するまでの遅延。

<br />

### `process`
<sup>`: int`</sup> <sup>**export**</sup>

アニメーションを処理するフレームタイプ。

<br />
