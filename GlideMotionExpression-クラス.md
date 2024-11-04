滑空アニメーションを構成するためのメソッドを含むクラスです。

> [!NOTE]
> [`MotionExpression`](./motionexpression-クラス) から派生したクラスです。

<br />

## 目次

**[メソッド](#メソッド)**

* [`preset`](#preset) <sup>**virtual**</sup> <sup>**override**</sup>
* [`delay`](#delay) <sup>**virtual**</sup> <sup>**override**</sup>
* [`process_default`](#process_default) <sup>**virtual**</sup> <sup>**override**</sup>
* [`process_physics`](#process_physics) <sup>**virtual**</sup> <sup>**override**</sup>
* [`set_power`](#set_power)
* [`set_time_constant`](#set_time_constant)
* [`set_rest_delta`](#set_rest_delta)
* [`prefer_velocity`](#prefer_velocity)
* [`prefer_position`](#prefer_position)
* [`from`](#from)
* [`to`](#to)
* [`by`](#by)

<br />

## メソッド

`GlideMotionExpression` は以下のメソッドを公開します。

<br />

### `preset`
<sup>`(value: String) -> GlideMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションに対しプリセットを適用します。

> [!TIP]
> 設定はプリセットで上書きされます。

<br />

### `delay`
<sup>`(value: float) -> GlideMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションを開始するまでの遅延を設定します。

<br />

### `process_default`
<sup>`() -> GlideMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションをアイドルフレームで処理するよう設定します。

> [!TIP]
> デフォルトでアイドルフレームで処理されます。

<br />

### `process_physics`
<sup>`() -> GlideMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションを物理フレームで処理するよう設定します。

<br />

### `set_power`
<sup>`(value: float) -> GlideMotionExpression`</sup>

このアニメーションの崩壊定数を設定します。

> [!TIP]
> 省略すると `0.8` になります。

<br />

### `set_time_constant`
<sup>`(value: float) -> GlideMotionExpression`</sup>

このアニメーションの時定数を設定します。

> [!TIP]
> 省略すると `0.35` になります。

<br />

### `set_rest_delta`
<sup>`(value: float) -> GlideMotionExpression`</sup>

このアニメーションを休止させる位置デルタを設定します。

> [!TIP]
> 省略すると `0.01` になります。

<br />

### `prefer_velocity`
<sup>`() -> GlideMotionExpression`</sup>

このアニメーションを速度を重視するよう設定します。

> [!TIP]
> デフォルトで速度を重視します。

<br />

### `prefer_position`
<sup>`() -> GlideMotionExpression`</sup>

このアニメーションを位置を重視するよう設定します。

<br />

### `from`
<sup>`(value: Variant) -> GlideMotionExpression`</sup>

このアニメーションの初期位置を設定します。

> [!TIP]
> 省略するとアニメーション開始直後の位置になります。

<br />

### `to`
<sup>`(value: Variant, auto_prefer := true) -> GlideMotionExpression`</sup>

このアニメーションの最終位置を設定します。

> [!TIP]
> 省略するとアニメーション開始直後の位置になります。

<br />

### `by`
<sup>`(value: Variant, auto_prefer := true) -> GlideMotionExpression`</sup>

このアニメーションの初期速度を設定します。

> [!TIP]
> 省略するとアニメーション開始直後の速度になります。

<br />
