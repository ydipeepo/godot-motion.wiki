バネアニメーションを構成するためのメソッドを含むクラスです。

> [!NOTE]
> [`MotionExpression`](./motionexpression-クラス) から派生したクラスです。

<br />

## 目次

**[メソッド](#メソッド)**

* [`preset`](#preset) <sup>**virtual**</sup> <sup>**override**</sup>
* [`delay`](#delay) <sup>**virtual**</sup> <sup>**override**</sup>
* [`process_default`](#process_default) <sup>**virtual**</sup> <sup>**override**</sup>
* [`process_physics`](#process_physics) <sup>**virtual**</sup> <sup>**override**</sup>
* [`set_stiffness`](#set_stiffness)
* [`set_damping`](#set_damping)
* [`set_mass`](#set_mass)
* [`set_rest_speed`](#set_rest_speed)
* [`set_rest_delta`](#set_rest_delta)
* [`limit_overdamping`](#limit_overdamping)
* [`limit_overshooting`](#limit_overshooting)
* [`from`](#from)
* [`to`](#to)
* [`by`](#by)

<br />

## メソッド

`SpringMotionExpression` は以下のメソッドを公開します。

<br />

### `preset`
<sup>`(value: String) -> SpringMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションに対しプリセットを適用します。

> [!TIP]
> 設定はプリセットで上書きされます。

<br />

### `delay`
<sup>`(value: float) -> SpringMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションを開始するまでの遅延を設定します。

<br />

### `process_default`
<sup>`() -> SpringMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションをアイドルフレームで処理するよう設定します。

> [!TIP]
> デフォルトでアイドルフレームで処理されます。

<br />

### `process_physics`
<sup>`() -> SpringMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このアニメーションを物理フレームで処理するよう設定します。

<br />

### `set_stiffness`
<sup>`(value: float) -> SpringMotionExpression`</sup>

このアニメーションの剛性を設定します。

> [!TIP]
> 省略すると `100.0` になります。

<br />

### `set_damping`
<sup>`(value: float) -> SpringMotionExpression`</sup>

このアニメーションの減衰を設定します。

> [!TIP]
> 省略すると `10.0` になります。

<br />

### `set_mass`
<sup>`(value: float) -> SpringMotionExpression`</sup>

このアニメーションの質量を設定します。

> [!TIP]
> 省略すると `1.0` になります。

<br />

### `set_rest_delta`
<sup>`(value: float) -> SpringMotionExpression`</sup>

このアニメーションを休止させる位置デルタを設定します。

> [!TIP]
> 省略すると `0.01` になります。

<br />

### `set_rest_speed`
<sup>`(value: float) -> SpringMotionExpression`</sup>

このアニメーションを休止させる速度を設定します。

> [!TIP]
> 省略すると `0.01` になります。

<br />

### `limit_overdamping`
<sup>`(value := true) -> SpringMotionExpression`</sup>

このアニメーションが過減衰とならないよう制限します。

> [!TIP]
> 省略すると `true` になります。

<br />

### `limit_overshooting`
<sup>`(value := true) -> SpringMotionExpression`</sup>

このアニメーションがオーバーシュートしないよう制限します。

> [!TIP]
> 省略すると `false` になります。

<br />

### `from`
<sup>`(value: Variant) -> SpringMotionExpression`</sup>

このアニメーションの初期位置を設定します。

> [!TIP]
> 省略するとアニメーション開始直後の位置になります。

<br />

### `to`
<sup>`(value: Variant, auto_prefer := true) -> SpringMotionExpression`</sup>

このアニメーションの最終位置を設定します。

> [!TIP]
> 省略するとアニメーション開始直後の位置になります。

<br />

### `by`
<sup>`(value: Variant, auto_prefer := true) -> SpringMotionExpression`</sup>

このアニメーションの初期速度を設定します。

> [!TIP]
> 省略するとアニメーション開始直後の速度になります。

<br />
