# مخطط قاعدة بيانات أثر

المصدر البرمجي الكامل للمخطط هو `db/schema.ts`، ومهاجرات D1 موجودة في `drizzle/`.

## العلاقات الأساسية

```mermaid
erDiagram
  USERS ||--o{ USER_ROLES : has
  USERS ||--o| PROFILES : owns
  USERS ||--o| CREATOR_PROFILES : creator
  USERS ||--o| BRAND_PROFILES : brand
  USERS ||--o{ USER_SESSIONS : opens
  USERS ||--o{ WALLETS : owns
  WALLETS ||--|| WALLET_BALANCES : has
  WALLETS ||--o{ WALLET_TRANSACTIONS : records
  USERS ||--o{ CAMPAIGNS : brand_owns
  CAMPAIGNS ||--o| CAMPAIGN_BUDGET : funded_by
  CAMPAIGNS ||--o{ CAMPAIGN_PARTICIPANTS : includes
  USERS ||--o{ CAMPAIGN_PARTICIPANTS : creator_joins
  CAMPAIGN_PARTICIPANTS ||--o{ SUBMISSIONS : sends
  SUBMISSIONS ||--o| SUBMISSION_METRICS : measures
  SUBMISSIONS ||--o{ SUBMISSION_METRIC_HISTORY : tracks
  USERS ||--o{ DISPUTES : opens
  USERS ||--o{ NOTIFICATIONS : receives
  USERS ||--o{ PAYMENT_METHODS : saves
  USERS ||--o{ CAMPAIGN_DRAFTS : drafts
```

## نطاقات البيانات

- الهوية: `users`, `profiles`, `creator_profiles`, `brand_profiles`, `admin_profiles`.
- الجلسات: `user_sessions`, `user_devices`.
- الصلاحيات: `user_roles`, `admin_roles`, `admin_permissions`, `admin_role_permissions`, `admin_user_roles`.
- التوثيق: `verification_requests`, `verification_documents`, `verification_reviews`, `verification_history`.
- الحملات: `campaigns`, `campaign_goals`, `campaign_metrics`, `campaign_rules`, `campaign_targeting`, `campaign_platforms`, `campaign_status_history`.
- الميزانية: `campaign_budget`, `campaign_budget_movements`, `wallet_holds`, `platform_fees`.
- المشاركات: `campaign_participants`, `campaign_invitations`, `submissions`, `submission_links`, `submission_evidence`, `submission_reviews`, `submission_status_history`.
- الإحصائيات والمخاطر: `submission_metrics`, `submission_metric_history`, `submission_flags`, `suspicious_activity`.
- المال: `wallets`, `wallet_balances`, `wallet_transactions`, `deposits`, `withdrawals`, `refunds`, `receipts`, `payment_methods`.
- النزاعات: `disputes`, `dispute_messages`, `dispute_evidence`, `dispute_decisions`.
- التخصيص: `user_preferences`, `notification_preferences`, `privacy_preferences`, `creator_favorites`, `campaign_drafts`.
- النظام: `creator_levels`, `system_settings`, `onboarding_steps`, `help_articles`, `legal_documents`, `audit_logs`, `rate_limit_buckets`, `idempotency_records`.

## قواعد النزاهة

- كل محفظة مرتبطة بمستخدم واحد، والاستعلامات الخاصة تقيد بـ`user_id`.
- كل حملة مرتبطة ببراند واحد، وعمليات البراند تقيد بـ`brand_id`.
- كل Submission مرتبط بصانع محتوى ومشارك وحملة.
- الحركات المالية لا تحذف، وتستخدم `idempotency_key` فريداً.
- الأرصدة تستخدم `version` لمنع التحديثات المتزامنة.
- ملفات R2 تحفظ مفاتيحها في جداول وثائق خاصة، ولا تُكشف مباشرة.
- `audit_logs` يسجل العمليات الحساسة دون تخزين كلمات مرور أو محتوى وثائق.
