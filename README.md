# XamGantt 子タスクを縮小状態で表示する

XamGantt で、子タスクを縮小 (折りたたんだ) 状態で表示するサンプルです。
XamGantt は、既定では親タスクの下の子タスクを展開して表示します。`Loaded` イベントで、`Project.RootTask.Tasks` の各タスクの `IsExpanded` を `false` にします。

詳しい解説は、KB 記事「[XamGantt 子タスクを縮小状態で表示する](https://kb.jp.infragistics.com/?p=6929)」を参照してください。

## ポイント

- [MainWindow.xaml.cs](XamGantt_WPF/MainWindow.xaml.cs): ダミーのプロジェクトを作り、`XamGantt1_Loaded` で各親タスクの `IsExpanded` を `false` にしています。
- [MainWindow.xaml](XamGantt_WPF/MainWindow.xaml): `XamGantt` の `Project` を `DataContext` にバインドし、タイムスケールを日と時間で表示します。

## 実行方法

Visual Studio でソリューション `XamGantt_WPF.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.0 で、Infragistics WPF 21.1 のアセンブリ (`InfragisticsWPF4.Controls.Schedules.XamGantt.v21.1` など) を参照しています。リポジトリにはアセンブリを含めていないので、Infragistics WPF をインストールしてから参照を解決してください。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
