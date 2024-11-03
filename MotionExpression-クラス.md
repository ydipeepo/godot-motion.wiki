アニメーションを構成するためのメソッドを含むクラスです。<br />
`Awaitable` を継承し XDUT Task で待機することができます。

<br />

## 目次

**[派生](#派生)**

**[メソッド](#メソッド)**

* [`get_state`](#get_state) <sup>**virtual**</sup> <sup>**override**</sup>
* [`wait`](#wait) <sup>**virtual**</sup> <sup>**async**</sup> <sup>**override**</sup>
* [`preset`](#preset) <sup>**virtual**</sup>
* [`delay`](#delay) <sup>**virtual**</sup>
* [`process_default`](#process_default) <sup>**virtual**</sup>
* [`process_physics`](#process_physics) <sup>**virtual**</sup>

<br />


## 派生

以下のクラスは `MotionExpression` から派生しています。

* [`SpringMotionExpression`](./springmotionexpression-クラス)
* [`GlideMotionExpression`](./glidemotionexpression-クラス)
* [`TweenMotionExpression`](./tweenmotionexpression-クラス)
* [`CancelMotionExpression`](./cancelmotionexpression-クラス)

<br />

## メソッド

`MotionExpression` は以下のメソッドを公開します。

<br />

### `get_state`
<sup>`() -> int`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションの状態を取得します。

> [!NOTE]
> 詳しくは [`Awaitable.get_state`](https://github.com/ydipeepo/xdut-task/wiki/awaitable-クラス#get_state) をご覧ください。

<br />

### `wait`
<sup>`(cancel: Cancel = null) -> Variant`</sup> <sup>**virtual**</sup> <sup>**async**</sup> <sup>**override**</sup>

このアニメーションが完了するまで待機します。

> [!NOTE]
> 詳しくは [`Awaitable.wait`](https://github.com/ydipeepo/xdut-task/wiki/awaitable-クラス#wait) をご覧ください。

<br />

### `delay`
<sup>`(value: float) -> MotionExpression`</sup> <sup>**virtual**</sup>

このアニメーションを開始するまでの遅延を設定します。

<br />

### `process_default`
<sup>`() -> MotionExpression`</sup> <sup>**virtual**</sup>

このアニメーションをアイドルフレームで処理するよう設定します。

> [!TIP]
> デフォルトでアイドルフレームで処理されます。

<br />

### `process_physics`
<sup>`() -> MotionExpression`</sup> <sup>**virtual**</sup>

このアニメーションを物理フレームで処理するよう設定します。

<br />
