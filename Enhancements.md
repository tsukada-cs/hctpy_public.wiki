# Enhancements
## Built-in enhancement methods

### stretch
データを出力フォーマットに合わせるためのもっとも基本的な操作は画像をストレッチすることです。データのストレッチには多くの異なる手法があり、それらはこれまでの例のようにキーワード辞書を与えることで設定されています。何も指定されない場合は、デフォルトでは線形ストレッチとなります。詳細は以下を参照してください。

#### linear
名前の意味する通り、インプットデータをアウトプットに対して線形にストレッチする変換です。デフォルトでは両スケールの5%のデータがカットされますが、`cutoffs=(0.005, 0.005)`引数をオーバーライドすることで変更可能です。
```
- name: stretch
  method: !!python/name:satpy.enhancements.stretch
  kwargs:
    stretch: linear
    cutoffs: (0.003, 0.005)
```
##### Note
このenhancementはdaskには最適化されていません。それは全てのデータに対して最小/最大を得る必要があるからです。

#### crude
crudeストレッチはデータをある値に限定するために使われます。これは線形ストレッチのカットオフなし版とも言えます。
```
- name: stretch
  method: !!python/name:satpy.enhancements.stretch
  kwargs:
    stretch: crude
    min_stretch: [0, 0, 0]
    max_stretch: [100, 100, 100]
```
このストレッチはmin_stretchよりもmax_stretchに大きな値を与えることによってデータを*反転*するためにも使用するできることに注目する価値があります。

#### histogram
#### gamma
#### crefl_scaling
#### cira_stretch
#### lookup
#### colorize
#### palettize
#### three_d_effect
*three_d_effect* enhancementは3*3カーネルをたたみこむことで、3D画像を提供します。ユーザーは重み(デフォルト：1.0)を決めることでストレッチの効果を調節可能です。例えば：
```
- name: 3d_effect
  method: !!python/name:satpy.enhancements.three_d_effect
  kwargs:
    weight: 1.0
```
#### btemp_threshold
