# MultiScene(Experimental)
SatpyのScneオブジェクトはある時間幅の一つの領域におけるデータを持ちます。これは極軌道衛星データや静止衛星の複数時間データ、その他特別なデータケースには適合しないことを意味します。そのようなケースにも対応できるよう、Satpyでは*MultiScene*クラスを提供しています。以下の例では、MultiSceneの基本的な扱いについて説明します。

#### 注意
これらの機能はまだ開発段階のため、今後もユーザーからのフィードバックや機能追加に伴い変更される可能性があります。

## Blending Scenes in MultiScene
MultiSceneに含まれる複数のSceneは異なる方法で合体されます。
### Stacking scenes
以下のコードは`MultiScene`オブジェクトの`blend()`メソッドを用いてVIIRSセンサで撮像された二つの別々のデータを積み重ねます。デフォルトの`blend`メソッドでは一つ目のデータセットがベースとなり反復しながらその後のデータセットを積み上げる`stack()`関数を用います。
```
>>> from satpy import Scene, MultiScene
>>> from glob import glob
>>> from pyresample.geometry import AreaDefinition
>>> my_area = AreaDefinition(...)
>>> scenes = [
...    Scene(reader='viirs_sdr', filenames=glob('/data/viirs/day_1/*t180*.h5')),
...    Scene(reader='viirs_sdr', filenames=glob('/data/viirs/day_2/*t180*.h5'))
... ]
>>> mscn = MultiScene(scenes)
>>> mscn.load(['I04'])
>>> new_mscn = mscn.resample(my_area)
>>> blended_scene = new_mscn.blend()
>>> blended_scene.save_datasets()
```

### Timeseries
`timeseries()`関数と一緒に`blend()`メソッドを使うことで、異なる時間を持つ複数のsceneを合体させることができます。一つの*Scene*が時間軸方向に拡張されたオブジェクトが返ってきます。`to_geoviews()`メソッドと一緒に使用すると、インタラクティブな時系列のBokehプロットを作成することができます。
```
>>> from satpy import Scene, MultiScene
>>> from satpy.multiscene import timeseries
>>> from glob import glob
>>> from pyresample.geometry import AreaDefinition
>>> my_area = AreaDefinition(...)
>>> scenes = [
...    Scene(reader='viirs_sdr', filenames=glob('/data/viirs/day_1/*t180*.h5')),
...    Scene(reader='viirs_sdr', filenames=glob('/data/viirs/day_2/*t180*.h5'))
... ]
>>> mscn = MultiScene(scenes)
>>> mscn.load(['I04'])
>>> new_mscn = mscn.resample(my_area)
>>> blended_scene = new_mscn.blend(blend_function=timeseries)
>>> blended_scene['I04']
<xarray.DataArray (time: 2, y: 1536, x: 6400)>
dask.array<shape=(2, 1536, 6400), dtype=float64, chunksize=(1, 1536, 4096)>
Coordinates:
  * time     (time) datetime64[ns] 2012-02-25T18:01:24.570942 2012-02-25T18:02:49.975797
Dimensions without coordinates: y, x
```

### Saving frames of an animation
MultiSceneはデータの"フレーム"をまとめて一つのアニメーションムービーファイルに出力できます。アニメーションの保存には*imageio* python ライブラリと多くの出力フォーマットに置いて`ffmpeg`コマンドラインツールがインストールされている必要があります。以下の例ではGOES-EAST ABIチャンネル１とチャンネル２フレームの時系列をMP4ムービーファイルに保存します。ファイルの時系列から*MultiScene*を作るには`MultiScene.from_files`クラスメソッドを用います。これは start time のグループファイルに`group_files()`関数を使います。
```
>>> from satpy import Scene, MultiScene
>>> from glob import glob
>>> mscn = MultiScene.from_files(glob('/data/abi/day_1/*C0[12]*.nc'), reader='abi_l1b')
>>> mscn.load(['C01', 'C02'])
>>> mscn.save_animation('{name}_{start_time:%Y%m%d_%H%M%S}.mp4', fps=2)
```
version 0.12からは、`from_files`と`group_files`関数が追加されました。異なる方法は以下をご覧ください。

これは一つのビデオフレームを計算し、MPEG-4ビデオファイルに書き出します。ユーザーにとってよりパワフルなシステムとして、キーワード引数`client`と`batch_size`を指定することで複数のフレームをdask`distributed`ライブラリ(インストールされていれば)によって並列計算することができます。`Client`オブジェクトを作成するための情報は[dask distributed](https://docs.dask.org/en/latest/setup/single-distributed.html)ドキュメントを参照してください。
もしclusterが動くのであれば、複数ノードによる恩恵を受けるために[dask jobqueue](https://jobqueue.dask.org/en/latest/index.html)を使用できます。

古いバージョンのSatpyでは、使う*Scene*オブジェクトを手動で作成することができます。`glob()`関数とforループは、ファイルをSceneオブジェクトにグループ化するために使用されます。個別に使用すると、必要なデータをロードできます。以下のコードは上記の`from_files`コードと同等です。
```
>>> from satpy import Scene, MultiScene
>>> from glob import glob
>>> scene_files = []
>>> for time_step in ['1800', '1810', '1820', '1830']:
...     scene_files.append(glob('/data/abi/day_1/*C0[12]*s???????{}*.nc'.format(time_step)))
>>> scenes = [
...     Scene(reader='abi_l1b', filenames=files) for files in sorted(scene_files)
... ]
>>> mscn = MultiScene(scenes)
>>> mscn.load(['C01', 'C02'])
>>> mscn.save_animation('{name}_{start_time:%Y%m%d_%H%M%S}.mp4', fps=2)
```
#### 注意
GIF画像はサポートされていますが、わずか数フレームから生成できるファイルサイズが大きいため推奨されません。

### Saving multiple scenes
`MultiScene`オブジェクトには、複数のSceneデータをディスクに保存するための`save_datasets()`メソッドが含まれています。デフォルトではこれは一度に1つのSceneで動作しますが、上記の`save_animation`メソッドと同様に、このメソッドはSceneを並列計算するためにキーワード引数`client`を介してdask分散`Client`オブジェクトを受け取ることができます。ただし、`geotiff`writerのように、現時点ではマルチプロセス操作をサポートしていないため、dask distributedで使用すると失敗することがあります。複数のSceneを保存するには：
```
>>> from satpy import Scene, MultiScene
>>> from glob import glob
>>> mscn = MultiScene.from_files(glob('/data/abi/day_1/*C0[12]*.nc'), reader='abi_l1b')
>>> mscn.load(['C01', 'C02'])
>>> mscn.save_datasets(base_dir='/path/for/output')
```
