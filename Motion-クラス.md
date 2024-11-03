XDUT Motion の起点となるクラスです。

<br />

## 目次

**[メソッド](#メソッド)**

* [`spring`](#spring) <sup>**static**</sup>
* [`spring_method`](#spring_method) <sup>**static**</sup>
* [`glide`](#glide) <sup>**static**</sup>
* [`glide_method`](#glide_method) <sup>**static**</sup>
* [`tween`](#tween) <sup>**static**</sup>
* [`tween_method`](#tween_method) <sup>**static**</sup>
* [`cancel`](#cancel) <sup>**static**</sup>
* [`cancel_method`](#cancel_method) <sup>**static**</sup>

<br />

## メソッド

`Motion` は以下のメソッドを公開します。

<br />

### `spring`
<sup><code>(object: Node, property_name: String, cancel: Cancel = null) -> [SpringMotionExpression](./SpringMotionExpression-クラス)</code></sup> <sup>**static**</sup>

プロパティに対しバネ (減衰振動) アニメーションをスケジュールします。

<br />

### `spring_method`
<sup><code>(object: Node, method_name: String, cancel: Cancel = null) -> [SpringMotionExpression](./SpringMotionExpression-クラス)</code></sup> <sup>**static**</sup>

メソッドに対しバネ (減衰振動) アニメーションをスケジュールします。

> [!TIP]
> メソッドは以下のシグネチャに一致している必要があります。
>
> * `(progress: float) -> void`

<br />

### `glide`
<sup><code>(object: Node, property_name: String, cancel: Cancel = null) -> [GlideMotionExpression](./GlideMotionExpression-クラス)</code></sup> <sup>**static**</sup>

プロパティに対し滑走 (指数関数減衰) アニメーションをスケジュールします。

<br />

### `glide_method`
<sup><code>(object: Node, method_name: String, cancel: Cancel = null) -> [GlideMotionExpression](./GlideMotionExpression-クラス)</code></sup> <sup>**static**</sup>

メソッドに対し滑走 (指数関数減衰) アニメーションをスケジュールします。

> [!TIP]
> メソッドは以下のシグネチャに一致している必要があります。
>
> * `(progress: float) -> void`

<br />

### `tween`
<sup><code>(object: Node, property_name: String, cancel: Cancel = null) -> [TweenMotionExpression](./TweenMotionExpression-クラス)</code></sup> <sup>**static**</sup>

プロパティに対し Tween アニメーションをスケジュールします。

> [!IMPORTANT]
> Tween アニメーションは加速度を持ちますが直前のアニメーションカーブを考慮しません。

<br />

### `tween_method`
<sup><code>(object: Node, method_name: String, cancel: Cancel = null) -> [TweenMotionExpression](./TweenMotionExpression-クラス)</code></sup> <sup>**static**</sup>

メソッドに対し Tween アニメーションをスケジュールします。

> [!IMPORTANT]
> Tween アニメーションは加速度を持ちますが直前のアニメーションカーブを考慮しません。

> [!TIP]
> メソッドは以下のシグネチャに一致している必要があります。
>
> * `(progress: float) -> void`

<br />

### `cancel`
<sup><code>(object: Node, property_name: String, cancel: Cancel = null) -> [CancelMotionExpression](./CancelMotionExpression-クラス)</code></sup> <sup>**static**</sup>

プロパティに対しアクティブになっているアニメーションをキャンセルします。

<br />

### `cancel_method`
<sup><code>(object: Node, method_name: String, cancel: Cancel = null) -> [CancelMotionExpression](./CancelMotionExpression-クラス)</code></sup> <sup>**static**</sup>

メソッドに対しアクティブになっているアニメーションをキャンセルします。

> [!TIP]
> メソッドは以下のシグネチャに一致している必要があります。
>
> * `(progress: float) -> void`

<br />
