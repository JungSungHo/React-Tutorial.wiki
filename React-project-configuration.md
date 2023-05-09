## Reactプロジェクトの構成

```
─── node_module（自動作成、ライブラリの格納）
─── public
    └── manifest.json （https://qiita.com/P-man_Brown/items/564b8197cb41275c05a3）
─── src
    ├── img (画像置き場)
    ├── pug (render先を指定)
    ├── ts (react外でjsを使うときに使用)
    ├── tsconfig.json（TypeScriptファイル（.tsファイル）と、それらをJavaScriptコードへコンパイルする際のコンパイルオプションなどを指定するファイル）
    └── tsx
        ├── index.tsx (エントリーポイント)
        ├── stores
        │   ├── index.ts (slicesディレクトリで作られたSliceを結合する)
        │   └── slices (このディレクトリ下で各sliceファイルを扱う) 
        ├── style（各page,componentのcssを切り分けたい時に使用)
        │   ├── GlobalStyle.tsx
        │   ├── components
        │   │   ├── atoms
        │   │   └── block
        │   ├── pages
        │   ├── resetStyle.tsx
        │   └── variables.tsx
        ├── utils(定数などを管理)
        └── views
            ├── api（Application Programming Interface）
            ├── components（使い回しのできる要素）
            │   ├── common（共通）
            ├── modules(機能を持ったcomponent)
            └── pages（各ページの呼び出し先）
                ├── login
                └── top
─── .gitignore （Gitによる追跡から特定のファイルを除外するための設定を書き込むファイル）
─── package-lock.json（`npm install`によって実際にインストールしたパッケージのバージョンのみ）
─── package.json （インストールすべきパッケージのバージョンの範囲）
─── README.md （使用法や注意事項などが記されたファイル）
```

※参考URL: https://qiita.com/Sotq_17/items/7c7ab9880597336b3ee5