Tween アニメーションを構成するためのメソッドを含むクラスです。

> [!NOTE]
> [`MotionExpression`](./motionexpression-クラス) から派生したクラスです。

<br />

## 目次

**[メソッド](#メソッド)**

* [`preset`](#preset) <sup>**virtual**</sup> <sup>**override**</sup>
* [`delay`](#delay) <sup>**virtual**</sup> <sup>**override**</sup>
* [`process_default`](#process_default) <sup>**virtual**</sup> <sup>**override**</sup>
* [`process_physics`](#process_physics) <sup>**virtual**</sup> <sup>**override**</sup>
* [`set_duration`](#set_duration)
* [`set_ease`](#set_ease)
* [`set_trans`](#set_trans)
* [`in_`](#in_)
* [`out`](#out)
* [`in_out`](#in_out)
* [`out_in`](#out_in)
* [`linear`](#linear)
* [`quad`](#quad)
* [`cubic`](#cubic)
* [`quart`](#quart)
* [`quint`](#quint)
* [`sine`](#sine)
* [`expo`](#expo)
* [`circ`](#circ)
* [`elastic`](#elastic)
* [`back`](#back)
* [`bounce`](#bounce)
* [`from`](#from)
* [`to`](#to)

<br />

## メソッド

`TweenMotionExpression` は以下のメソッドを公開します。

<br />

### `preset`
<sup>`(value: String) -> TweenMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションに対しプリセットを適用します。

> [!TIP]
> 設定はプリセットで上書きされます。

<br />

### `delay`
<sup>`(value: float) -> TweenMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションを開始するまでの遅延を設定します。

<br />

### `process_default`
<sup>`() -> TweenMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションをアイドルフレームで処理するよう設定します。

> [!TIP]
> デフォルトでアイドルフレームで処理されます。

<br />

### `process_physics`
<sup>`() -> TweenMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションを物理フレームで処理するよう設定します。

<br />

### `set_duration`
<sup>`(value: float) -> TweenMotionExpression`</sup>

このアニメーションの期間を設定します。

> [!TIP]
> 省略すると 1 秒 (`1.0`) になります。

<br />

### `set_ease`
<sup>`(value: int) -> TweenMotionExpression`</sup>

このアニメーションのイージング関数を設定します。

> [!TIP]
> 省略すると `Tween.EASE_IN_OUT` になります。

<br />

### `set_trans`
<sup>`(value: int) -> TweenMotionExpression`</sup>

このアニメーションのトランジション関数を設定します。

> [!TIP]
> 省略すると `Tween.TRANS_LINEAR` になります。

<br />

### `in_`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのイージング関数に `Tween.EASE_IN` を設定します。

> [!TIP]
> 加速していくような動きになります。

<br />

### `out`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのイージング関数に `Tween.EASE_OUT` を設定します。

> [!TIP]
> 減速していくような動きになります。

<br />

### `in_out`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのイージング関数に `Tween.EASE_IN_OUT` を設定します。

> [!TIP]
> 中間まで加速していき、そこから減速していくような動きになります。

<br />

### `out_in`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのイージング関数に `Tween.EASE_OUT_IN` を設定します。

> [!TIP]
> 中間まで原則していき、そこから加速していくような動きになります。

<br />

### `linear`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのトランジション関数に `Tween.TRANS_LINEAR` を設定します。

> [!TIP]
> 線形補間します。

<br />

### `quad`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのトランジション関数に `Tween.TRANS_QUAD` を設定します。

> [!TIP]
> 二次補間します。

<br />

### `cubic`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのトランジション関数に `Tween.TRANS_CUBIC` を設定します。

> [!TIP]
> 三次補間します。

<br />

### `quart`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのトランジション関数に `Tween.TRANS_QUART` を設定します。

> [!TIP]
> 四次補間します。

<br />

### `quint`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのトランジション関数に `Tween.TRANS_QUINT` を設定します。

> [!TIP]
> 五次補間します。

<br />

### `sine`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのトランジション関数に `Tween.TRANS_SINE` を設定します。

> [!TIP]
> 正弦関数で補間します。

<br />

### `expo`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのトランジション関数に `Tween.TRANS_EXPO` を設定します。

> [!TIP]
> 指数関数で補間します。

<br />

### `circ`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのトランジション関数に `Tween.TRANS_CIRC` を設定します。

> [!TIP]
> 平方根で補間します。

<br />

### `elastic`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのトランジション関数に `Tween.TRANS_ELASTIC` を設定します。

> [!TIP]
> 弾性的な動きで補間します。

<br />

### `back`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのトランジション関数に `Tween.TRANS_BACK` を設定します。

> [!TIP]
> バックアウト的な動きで補間します。

<br />

### `bounce`
<sup>`() -> TweenMotionExpression`</sup>

このアニメーションのトランジション関数に `Tween.TRANS_BOUNCE` を設定します。

> [!TIP]
> 跳ねるような動きで補間します。

<br />

### `from`
<sup>`(value: Variant) -> TweenMotionExpression`</sup>

このアニメーションの初期位置を設定します。

> [!TIP]
> 省略するとアニメーション開始直後の位置になります。

<br />

### `from`
<sup>`(value: Variant) -> TweenMotionExpression`</sup>

このアニメーションの最終位置を設定します。

> [!TIP]
> 省略するとアニメーション開始直後の位置になります。

<br />
