# Resampling
Satpyは地理的位置データを投影座標にリサンプリングする複数のアルゴリズムを持っています。Satpyでもっとも簡単な方法は、`Scene`オブジェクトの`resample()`メソッドを使用することです。リサンプリング後のデータにも追加機能を使用可能です。以下はSatpyのリサンプリングにおける詳細な情報で、キーワード引数はAPIドキュメントとリンクしています。

## Resampling algorithms
|Resampler|Description|Related|
|---|---|---|
|nearest|最近傍|`KDTreeResampler`|
|ewa|楕円型重み付き平均|`EWAResampler`|
|native|ネイティブ|`NativeResampler`|
|bilinear|バイリニア|`BilinearResampler`|

リサンプリングアルゴリズムは`resampler`キーワード引数で特定されます(デフォルトは`nearest`)。
```
>>> scn = Scene(...)
>>> euro_scn = grobal_scene.resample('euro4', resampler='nearest')
```
### 注意
いくつかのリサンプリングアルゴリズムは想定したデータ形態にしか適用できない場合があります。例えば、EWAリサンプリングは極軌道衛星データを想定しており、"scan line"上でのデータ欠損を許容している。アルゴリムに関するより詳細な情報はAPIドキュメントを参照してください。

## Resampling for comparison and composites
全てのリサンプラーは異なる解像度で共通の領域を持つデータセットに対しても適用できるが、'native'リサンプラを使うことで、同じ領域のデータセットで共通の解像度を持たせることができます。これは異なる解像度を持つデータを合成するときに非常に有用です。
```
>>> new_scn = scn.resample(resampler='native')
```
デフォルトなら、このリサンプリングは`highest resolution area`が読み込まれたデータセット内で共有されます。低解像度に合わせることも簡単にできます：
```
>>> new_scn = scn.resample(scn.min_area(), resampler='native')
```
最低でも最高でもない解像度エリアを指定した場合でもメソッドは動くが、実際の振る舞いは未実装です。

## Caching for geostationary data
Satpyはデータセットのリサンプルにおける計算量を削減するためにベストを尽くしますが、それは実行中の過程/スクリプトの間だけで、それが終わると中間的な情報は捨てます。`nearest`や`bilinear`のようないくつかのリサンプリングアルゴリズムは、中間データをディスクの*cache_dir* 辞書にキャッシュすることで、次の実行時に恩恵を受けることができます。これは静止軌道衛星データで位置とターゲットピクセルが不変の場合にもっとも効果的です。
```
>>> new_scn = scn.resample('euro4', cache_dir='/path/to/cache_dir')
```
特定のアルゴリズムのキャッシングによる有用性や限界が知りたければ、ドキュメントを参照してください。

## Create custom area definition
リサンプリングメソッドの適用可能な領域を作成するための情報は`pyresample.geometry.AreaDefinition`を参照してください：
```
>>> from pyresample.geometry import AreaDefinition
>>> my_area = AreaDefinition(...)
>>> local_scene = global_scene.resample(my_area)
```

## Create dynamic area definition
より詳細な情報は`pyresample.geometry.DynamicAreaDefinition`を参照してください。

サンプルはそのうち...

## Store area definitions
領域定義はYAMLファイル(詳細は[pyresampleのドキュメント](http://pyresample.readthedocs.io/en/stable/geo_def.html#pyresample-utils)を参照)を編集することで追加でき、pyresampleのメソッドで読み込まれます。
```
>>> from pyresample.utils import parse_area_file
>>> my_area = parse_area_file('my_areas.yaml', 'my_area')[0]
```
サンプルはそのうち...