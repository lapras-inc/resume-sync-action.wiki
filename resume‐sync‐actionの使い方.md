## LAPRAS API KEYの取得
自分のCareerページの読み込み・書き込み権限を得るために、[LAPRASのAPI KEY 取得ページ](https://lapras.com/config/api-key) からAPI KEYを取得します。

<img width="800" alt="image" src="https://github.com/user-attachments/assets/5bc7aa0a-d0b7-4140-80c4-d514815fc0c9" />

## 利用するLLMのAPI KEYを取得
職務経歴書のデータ抽出・整形のために利用するLLMプロバイダーのAPI KEYを取得します。
特に希望がなければOpenAIをご利用ください。

- [OpenAI API Key](https://platform.openai.com/api-keys)
- [Anthropic API Key](https://console.anthropic.com/settings/keys)
- [Google AI API Key](https://makersuite.google.com/app/apikey)

<img width="800" alt="CleanShot 2025-08-08 at 17 53 01@2x" src="https://github.com/user-attachments/assets/3c055386-4a54-4eb4-8386-a48bfde77376" />

## GitHub Actions の secretsへの設定
職務経歴書を管理しているGitHubリポジトリのseacretsに先ほど取得したLAPRAS API KEYとLLMプロバイダーのAPI KEYを設定します。

Settings -> Secrets and variables -> Actions へ移動

<img width="800" alt="CleanShot 2025-08-08 at 17 57 36@2x" src="https://github.com/user-attachments/assets/b00f4b88-8bb7-4c65-a463-fb7010614aa9" />

New repository secret を押してsecretを追加

<img width="800" alt="image" src="https://github.com/user-attachments/assets/d5924aaf-a916-4bf5-8575-1092af0a02cb" />

## GitHub Actionsの設定

職務経歴書を管理しているGitHubリポジトリのGitHub Actionsにresume-sync-actionのActionを追加します。

```
touch .github/workflows/resume-sync.yml
```

resume.mdの部分は、ご自身のリポジトリのresumeのパスに変更してください。
また、withの環境変数の部分も先ほど設定したsecretの変数名に変更してください。

```yml
name: Sync Resume to LAPRAS

on:
  push:
    branches:
      - main
      - master
    paths:
      - 'resume.md' # 職務経歴書markdownファイルのパスを指定
  workflow_dispatch:

jobs:
  sync:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4

      - name: Sync Resume to LAPRAS
        uses: lapras-inc/resume-sync-action@v0.1.0
        with:
          # 職務経歴書markdownファイルのパス
          resume_path: ./resume.md
          # LAPRASの設定画面で発行したAPIキー
          lapras_api_key: ${{ secrets.LAPRAS_API_KEY }}
          # 利用するLLMのAPIキー
          openai_api_key: ${{ secrets.OPENAI_API_KEY }}
          # google_generative_ai_api_key: ${{ secrets.GOOGLE_GENERATIVE_AI_API_KEY }}
          # anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

## GitHub Actionsの起動

LAPRAS Careerページへの同期は、pathsで指定した職務経歴書のファイルの変更による自動起動、もしくは手動実行できます。

手動実行する場合は、Actions -> Sync Resume to LAPRASを選択し、Run Workflowを押してください。

<img width="800" alt="CleanShot 2025-08-08 at 18 08 47@2x" src="https://github.com/user-attachments/assets/0c111ebb-fe3b-4e4c-a966-ba8d57b9bdcb" />

成功すれば同期完了です 🎉 
[LAPRASのCareerページ](https://lapras.com/cv)にアクセスして結果をご確認ください。

また、同期結果の詳細（before, after, diff）はGitHub ActionsのArtifactに保存されるので、もし変更を戻したい場合はそちらをご利用ください。

<img width="800" alt="CleanShot 2025-08-08 at 18 11 26@2x" src="https://github.com/user-attachments/assets/129ac3ee-1923-466e-bf2e-041b4ca5757e" />

