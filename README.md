# AWS サーバーレスコンテナ基盤構築（Amazon ECS on Fargate / ALB / CloudFormation）

## 1. プロジェクト概要
従来の仮想サーバー（EC2）によるOS管理・パッチ適用の運用負荷を削減し、モダナイゼーション案件で主流となるコンテナ基盤を構築するため、Amazon ECS on Fargate を用いたサーバーレスWeb基盤を CloudFormation（YAML）で一気通貫でコード化（IaC）しました。

---

## 2. システム構成図

```mermaid
flowchart LR
    User([インターネット / ユーザー]) -->|HTTP: 80| IGW[Internet Gateway]

    subgraph VPC [VPC: 10.2.0.0/16]
        IGW --> ALB[ALB: alb-sg]

        subgraph ECS [ECS Cluster: modern-web-cluster]
            subgraph AZ1 [ap-northeast-1a]
                Task1[Fargate Task 1<br>Nginx Container / SG制御]
            end
            subgraph AZ2 [ap-northeast-1c]
                Task2[Fargate Task 2<br>Nginx Container / SG制御]
            end
        end

        ALB -->|HTTP: 80 / TargetType: ip| Task1
        ALB -->|HTTP: 80 / TargetType: ip| Task2
    end

    ECR[(Amazon ECR Public<br>Nginx Image)] -.->|イメージ自動Pull| Task1
    ECR -.->|イメージ自動Pull| Task2
```

---

## 3. 使用技術・AWSサービス一覧

| カテゴリ | サービス / 技術 | 用途・設計意図 |
| :--- | :--- | :--- |
| **コンテナ基盤** | Amazon ECS, AWS Fargate, Amazon ECR Public | サーバーレス実行環境（Fargate）によるOS管理レス化およびコンテナの自動復旧 |
| **負荷分散・ネットワーク** | ALB, Target Group (`ip`モード), VPC, Subnet (Multi-AZ) | 2つのAZ（1a / 1c）に分散配置されたFargateタスクへのHTTPトラフィック分散 |
| **セキュリティ・権限** | IAM Role (`ECSTaskExecutionRole`), Security Group | タスク実行用の最小権限IAMロール付与、およびALB経由のHTTP通信のみを許可するSG制御 |
| **IaC（自動化）** | AWS CloudFormation (YAML) | ネットワーク・ALB・ECSクラスター・タスク定義・サービスの全自動構築および一括破棄 |

---

## 4. 工夫したポイント（実務視点の設計意図）

1. **サーバーレスコンテナ（Fargate）採用による運用・保守コストの削減**
   * EC2インスタンスを管理する従来の構成と比較し、OSのセキュリティパッチ適用やミドルウェアの保守が不要となる AWS Fargate を採用しました。
   * ネットワークモードに `awsvpc` を指定し、各コンテナ（タスク）へ専用のENI（ネットワークインターフェース）とセキュリティグループを直接割り当てるセキュアな構成としています。
2. **マルチAZ冗長化と高速な自己修復（Self-Healing）の実現**
   * ECSサービスの必要タスク数（DesiredCount）を `2` に設定し、`ap-northeast-1a` と `ap-northeast-1c` の2拠点にタスクを分散配置しました。
   * 検証として稼働中のタスクを1つ手動停止させた際、ECSサービスが異常を即座に検知し、EC2の起動よりも圧倒的に高速に新規タスクを自動プロビジョニングして2台体制へ復旧する挙動を確認しました。
3. **IAMロールによる安全なコンテナイメージ取得**
   * タスク実行ロール（`AmazonECSTaskExecutionRolePolicy`）をコード内で定義し、コンテナ起動時にECRから安全にイメージを取得できる最小権限設計を実装しました。

---

## 5. 動作確認エビデンス
<img width="1737" height="735" alt="FireShot Capture 657 - Welcome to nginx!_ -  ecs-fa-myalb-wn4v87xw5mre-149588062 ap-northeast-1 elb amazonaws com" src="https://github.com/user-attachments/assets/23b8cb57-7316-42a2-9283-b6cc12dabc9c" />
<img width="1737" height="735" alt="FireShot Capture 658 - サービスタスク - Elastic Container Service - New Project_ -  562984408789-qirshxud ap-northeast-1 console aws amazon com" src="https://github.com/user-attachments/assets/f3ff35ac-3b33-43d2-9dd0-f3cdcb74defb" />
<img width="1737" height="735" alt="FireShot Capture 659 - サービスタスク - Elastic Container Service - New Project_ -  562984408789-qirshxud ap-northeast-1 console aws amazon com" src="https://github.com/user-attachments/assets/1d8365e7-3db3-4b12-b4d4-0b797eafc4cf" />
