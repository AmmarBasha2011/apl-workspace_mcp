# مكتبة workspace_mcp للغة APL

مكتبة auth للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `auth`.

## التثبيت

```
عمار مكتبة تحميل workspace_mcp
```

أو من داخل مشروعك:

```apl
استورد auth
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `auth`، فلازم تكون متسطبة:

```
pip install workspace-mcp
```

## الكلمات اللي بتضيفها

**169 عنصراً عربياً** (الدوال: 76، الثوابت: 93).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `اوث_بورت_ريسولفير_بورت_إعداد_خطأ` | `auth.port_resolver.PortConfigError` | دالة |
| `اوث_بورت_ريسولفير_ريسولف_بورت` | `auth.port_resolver.resolve_port` | دالة |
| `اوث_بورت_ريسولفير_نو_افيلابل_بورت_خطأ` | `auth.port_resolver.NoAvailablePortError` | دالة |
| `اوث_بيرميسيونس_بارس_بيرميسيونس_ارج` | `auth.permissions.parse_permissions_arg` | دالة |
| `اوث_بيرميسيونس_جلب_الويد_سكوبيس_ضبط` | `auth.permissions.get_allowed_scopes_set` | دالة |
| `اوث_بيرميسيونس_جلب_بيرميسيونس` | `auth.permissions.get_permissions` | دالة |
| `اوث_بيرميسيونس_جلب_سكوبيس_فور_اتحاد` | `auth.permissions.get_scopes_for_union` | دالة |
| `اوث_بيرميسيونس_جلب_سكوبيس_فور_بيرميسيون` | `auth.permissions.get_scopes_for_permission` | دالة |
| `اوث_بيرميسيونس_جلب_فاليد_ليفيلس` | `auth.permissions.get_valid_levels` | دالة |
| `اوث_بيرميسيونس_جلب_كل_بيرميسيون_سكوبيس` | `auth.permissions.get_all_permission_scopes` | دالة |
| `اوث_بيرميسيونس_ضبط_بيرميسيونس` | `auth.permissions.set_permissions` | دالة |
| `اوث_بيرميسيونس_هل_اكتيون_دينيد` | `auth.permissions.is_action_denied` | دالة |
| `اوث_بيرميسيونس_هل_بيرميسيونس_نمط` | `auth.permissions.is_permissions_mode` | دالة |
| `اوث_سكوبيس_جلب_سكوبيس_فور_تولس` | `auth.scopes.get_scopes_for_tools` | دالة |
| `اوث_سكوبيس_جلب_كل_اقرأ_فقط_سكوبيس` | `auth.scopes.get_all_read_only_scopes` | دالة |
| `اوث_سكوبيس_جلب_كورينت_سكوبيس` | `auth.scopes.get_current_scopes` | دالة |
| `اوث_سكوبيس_ضبط_اقرأ_فقط` | `auth.scopes.set_read_only` | دالة |
| `اوث_سكوبيس_ضبط_ينابليد_تولس` | `auth.scopes.set_enabled_tools` | دالة |
| `اوث_سكوبيس_هل_اقرأ_فقط_نمط` | `auth.scopes.is_read_only_mode` | دالة |
| `اوث_سكوبيس_يملك_ريكويريد_سكوبيس` | `auth.scopes.has_required_scopes` | دالة |
| `اوث_كريدينتيال_ستور_GCS_كريدينتيال_ستور` | `auth.credential_store.GCSCredentialStore` | دالة |
| `اوث_كريدينتيال_ستور_GCS_كريدينتيال_ستور_احذف_كريدينتيال` | `auth.credential_store.GCSCredentialStore.delete_credential` | دالة |
| `اوث_كريدينتيال_ستور_GCS_كريدينتيال_ستور_جلب_كريدينتيال` | `auth.credential_store.GCSCredentialStore.get_credential` | دالة |
| `اوث_كريدينتيال_ستور_GCS_كريدينتيال_ستور_ستور_كريدينتيال` | `auth.credential_store.GCSCredentialStore.store_credential` | دالة |
| `اوث_كريدينتيال_ستور_GCS_كريدينتيال_ستور_فيريفي_كميك` | `auth.credential_store.GCSCredentialStore.verify_cmek` | دالة |
| `اوث_كريدينتيال_ستور_GCS_كريدينتيال_ستور_قائمة_وسيرس` | `auth.credential_store.GCSCredentialStore.list_users` | دالة |
| `اوث_كريدينتيال_ستور_جلب_سيليكتيد_باكيند` | `auth.credential_store.get_selected_backend` | دالة |
| `اوث_كريدينتيال_ستور_جلب_كريدينتيال_ستور` | `auth.credential_store.get_credential_store` | دالة |
| `اوث_كريدينتيال_ستور_ضبط_كريدينتيال_ستور` | `auth.credential_store.set_credential_store` | دالة |
| `اوث_كريدينتيال_ستور_كريدينتيال_ستور` | `auth.credential_store.CredentialStore` | دالة |
| `اوث_كريدينتيال_ستور_كريدينتيال_ستور_احذف_كريدينتيال` | `auth.credential_store.CredentialStore.delete_credential` | دالة |
| `اوث_كريدينتيال_ستور_كريدينتيال_ستور_جلب_كريدينتيال` | `auth.credential_store.CredentialStore.get_credential` | دالة |
| `اوث_كريدينتيال_ستور_كريدينتيال_ستور_ستور_كريدينتيال` | `auth.credential_store.CredentialStore.store_credential` | دالة |
| `اوث_كريدينتيال_ستور_كريدينتيال_ستور_قائمة_وسيرس` | `auth.credential_store.CredentialStore.list_users` | دالة |
| `اوث_كريدينتيال_ستور_لوكال_ديريكتوري_كريدينتيال_ستور` | `auth.credential_store.LocalDirectoryCredentialStore` | دالة |
| `اوث_كريدينتيال_ستور_لوكال_ديريكتوري_كريدينتيال_ستور_احذف_كريدينتيال` | `auth.credential_store.LocalDirectoryCredentialStore.delete_credential` | دالة |
| `اوث_كريدينتيال_ستور_لوكال_ديريكتوري_كريدينتيال_ستور_جلب_كريدينتيال` | `auth.credential_store.LocalDirectoryCredentialStore.get_credential` | دالة |
| `اوث_كريدينتيال_ستور_لوكال_ديريكتوري_كريدينتيال_ستور_ستور_كريدينتيال` | `auth.credential_store.LocalDirectoryCredentialStore.store_credential` | دالة |
| `اوث_كريدينتيال_ستور_لوكال_ديريكتوري_كريدينتيال_ستور_قائمة_وسيرس` | `auth.credential_store.LocalDirectoryCredentialStore.list_users` | دالة |
| `اوث_كلينت_سيكريتس_جلب_كلينت_سيكريتس_مسار` | `auth.client_secrets.get_client_secrets_path` | دالة |
| `اوث_كلينت_سيكريتس_حمّل_كلينت_سيكريتس_ملف` | `auth.client_secrets.load_client_secrets_file` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد` | `auth.oauth_config.OAuthConfig` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_جلب_الويد_وريجينس` | `auth.oauth_config.OAuthConfig.get_allowed_origins` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_جلب_اوثوريزاتيون_سيرفير_ميتاداتا` | `auth.oauth_config.OAuthConfig.get_authorization_server_metadata` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_جلب_ترانسبورت_نمط` | `auth.oauth_config.OAuthConfig.get_transport_mode` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_جلب_ريديريكت_وريس` | `auth.oauth_config.OAuthConfig.get_redirect_uris` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_جلب_وث_أساس_ورل` | `auth.oauth_config.OAuthConfig.get_oauth_base_url` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_جلب_ينفيرونمينت_سوماري` | `auth.oauth_config.OAuthConfig.get_environment_summary` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_ديتيكت_وث_فيرسيون` | `auth.oauth_config.OAuthConfig.detect_oauth_version` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_ضبط_ترانسبورت_نمط` | `auth.oauth_config.OAuthConfig.set_transport_mode` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_فاليدات_ريديريكت_وري` | `auth.oauth_config.OAuthConfig.validate_redirect_uri` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_هل_بوبليك_كلينت` | `auth.oauth_config.OAuthConfig.is_public_client` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_هل_سيرفيك_اكاونت_ينابليد` | `auth.oauth_config.OAuthConfig.is_service_account_enabled` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_هل_كونفيجوريد` | `auth.oauth_config.OAuthConfig.is_configured` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_هل_وث_21_ينابليد` | `auth.oauth_config.OAuthConfig.is_oauth21_enabled` | دالة |
| `اوث_وث_إعداد_O_اوث_إعداد_هل_يكستيرنال_وث_21_بروفيدير` | `auth.oauth_config.OAuthConfig.is_external_oauth21_provider` | دالة |
| `اوث_وث_إعداد_جلب_الويد_وريجينس` | `auth.oauth_config.get_allowed_origins` | دالة |
| `اوث_وث_إعداد_جلب_ترانسبورت_نمط` | `auth.oauth_config.get_transport_mode` | دالة |
| `اوث_وث_إعداد_جلب_ريديريكت_وريس` | `auth.oauth_config.get_redirect_uris` | دالة |
| `اوث_وث_إعداد_جلب_وث_أساس_ورل` | `auth.oauth_config.get_oauth_base_url` | دالة |
| `اوث_وث_إعداد_جلب_وث_إعداد` | `auth.oauth_config.get_oauth_config` | دالة |
| `اوث_وث_إعداد_جلب_وث_ريديريكت_وري` | `auth.oauth_config.get_oauth_redirect_uri` | دالة |
| `اوث_وث_إعداد_ريلود_وث_إعداد` | `auth.oauth_config.reload_oauth_config` | دالة |
| `اوث_وث_إعداد_ضبط_ترانسبورت_نمط` | `auth.oauth_config.set_transport_mode` | دالة |
| `اوث_وث_إعداد_هل_تروست_جاتيوي_يدينتيتي` | `auth.oauth_config.is_trust_gateway_identity` | دالة |
| `اوث_وث_إعداد_هل_ستاتيليس_نمط` | `auth.oauth_config.is_stateless_mode` | دالة |
| `اوث_وث_إعداد_هل_سيرفيك_اكاونت_ينابليد` | `auth.oauth_config.is_service_account_enabled` | دالة |
| `اوث_وث_إعداد_هل_وث_21_ينابليد` | `auth.oauth_config.is_oauth21_enabled` | دالة |
| `اوث_وث_إعداد_هل_وث_كونفيجوريد` | `auth.oauth_config.is_oauth_configured` | دالة |
| `اوث_وث_إعداد_هل_يكستيرنال_وث_21_بروفيدير` | `auth.oauth_config.is_external_oauth21_provider` | دالة |
| `اوث_وث_بروكسي_إعداد_جلب_وث_بروكسي_جوجل_برومبت_كوارجس` | `auth.oauth_proxy_config.get_oauth_proxy_google_prompt_kwargs` | دالة |
| `اوث_وث_بروكسي_إعداد_جلب_وث_بروكسي_كونسينت_كوارجس` | `auth.oauth_proxy_config.get_oauth_proxy_consent_kwargs` | دالة |
| `اوث_وث_بروكسي_إعداد_جلب_وث_بروكسي_يكسبيري_كوارجس` | `auth.oauth_proxy_config.get_oauth_proxy_expiry_kwargs` | دالة |
| `اوث_وث_ريسبونسيس_إنشاء_خطأ_ريسبونس` | `auth.oauth_responses.create_error_response` | دالة |
| `اوث_وث_ريسبونسيس_إنشاء_سوكسيس_ريسبونس` | `auth.oauth_responses.create_success_response` | دالة |
| `اوث_وث_ريسبونسيس_إنشاء_سيرفير_خطأ_ريسبونس` | `auth.oauth_responses.create_server_error_response` | دالة |
| `اوث_بورت_ريسولفير_افتراضي_بريفيريد_PORT` | `auth.port_resolver.DEFAULT_PREFERRED_PORT` | ثابت |
| `اوث_بورت_ريسولفير_افتراضي_فالباك_COUNT` | `auth.port_resolver.DEFAULT_FALLBACK_COUNT` | ثابت |
| `اوث_بورت_ريسولفير_ريسولفيد_PORT_ENV` | `auth.port_resolver.RESOLVED_PORT_ENV` | ثابت |
| `اوث_بيرميسيونس_CHAT_WRITE_SCOPE` | `auth.permissions.CHAT_WRITE_SCOPE` | ثابت |
| `اوث_بيرميسيونس_CHAT_ريدونلي_SCOPE` | `auth.permissions.CHAT_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_CHAT_سباسيس_SCOPE` | `auth.permissions.CHAT_SPACES_SCOPE` | ثابت |
| `اوث_بيرميسيونس_CHAT_سباسيس_ريدونلي_SCOPE` | `auth.permissions.CHAT_SPACES_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_CHAT_ميمبيرشيبس_ريدونلي_SCOPE` | `auth.permissions.CHAT_MEMBERSHIPS_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_DOCS_WRITE_SCOPE` | `auth.permissions.DOCS_WRITE_SCOPE` | ثابت |
| `اوث_بيرميسيونس_DOCS_ريدونلي_SCOPE` | `auth.permissions.DOCS_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_DRIVE_FILE_SCOPE` | `auth.permissions.DRIVE_FILE_SCOPE` | ثابت |
| `اوث_بيرميسيونس_DRIVE_SCOPE` | `auth.permissions.DRIVE_SCOPE` | ثابت |
| `اوث_بيرميسيونس_DRIVE_ريدونلي_SCOPE` | `auth.permissions.DRIVE_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_FORMS_BODY_SCOPE` | `auth.permissions.FORMS_BODY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_FORMS_BODY_ريدونلي_SCOPE` | `auth.permissions.FORMS_BODY_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_FORMS_ريسبونسيس_ريدونلي_SCOPE` | `auth.permissions.FORMS_RESPONSES_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_GMAIL_SEND_SCOPE` | `auth.permissions.GMAIL_SEND_SCOPE` | ثابت |
| `اوث_بيرميسيونس_GMAIL_ريدونلي_SCOPE` | `auth.permissions.GMAIL_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_GMAIL_سيتينجس_BASIC_SCOPE` | `auth.permissions.GMAIL_SETTINGS_BASIC_SCOPE` | ثابت |
| `اوث_بيرميسيونس_GMAIL_كومبوس_SCOPE` | `auth.permissions.GMAIL_COMPOSE_SCOPE` | ثابت |
| `اوث_بيرميسيونس_GMAIL_لابيلس_SCOPE` | `auth.permissions.GMAIL_LABELS_SCOPE` | ثابت |
| `اوث_بيرميسيونس_GMAIL_موديفي_SCOPE` | `auth.permissions.GMAIL_MODIFY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_TASKS_SCOPE` | `auth.permissions.TASKS_SCOPE` | ثابت |
| `اوث_بيرميسيونس_TASKS_ريدونلي_SCOPE` | `auth.permissions.TASKS_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_سكريبت_بروجيكتس_SCOPE` | `auth.permissions.SCRIPT_PROJECTS_SCOPE` | ثابت |
| `اوث_بيرميسيونس_سكريبت_بروجيكتس_ريدونلي_SCOPE` | `auth.permissions.SCRIPT_PROJECTS_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_سكريبت_بروسيسيس_ريدونلي_SCOPE` | `auth.permissions.SCRIPT_PROCESSES_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_سكريبت_ديبلويمينتس_SCOPE` | `auth.permissions.SCRIPT_DEPLOYMENTS_SCOPE` | ثابت |
| `اوث_بيرميسيونس_سكريبت_ديبلويمينتس_ريدونلي_SCOPE` | `auth.permissions.SCRIPT_DEPLOYMENTS_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_سكريبت_سكريبتاب_SCOPE` | `auth.permissions.SCRIPT_SCRIPTAPP_SCOPE` | ثابت |
| `اوث_بيرميسيونس_سكريبت_ميتريكس_SCOPE` | `auth.permissions.SCRIPT_METRICS_SCOPE` | ثابت |
| `اوث_بيرميسيونس_سكريبت_يكستيرنال_ريكويست_SCOPE` | `auth.permissions.SCRIPT_EXTERNAL_REQUEST_SCOPE` | ثابت |
| `اوث_بيرميسيونس_سليديس_SCOPE` | `auth.permissions.SLIDES_SCOPE` | ثابت |
| `اوث_بيرميسيونس_سليديس_ريدونلي_SCOPE` | `auth.permissions.SLIDES_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_شيتس_WRITE_SCOPE` | `auth.permissions.SHEETS_WRITE_SCOPE` | ثابت |
| `اوث_بيرميسيونس_شيتس_ريدونلي_SCOPE` | `auth.permissions.SHEETS_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_كاليندار_SCOPE` | `auth.permissions.CALENDAR_SCOPE` | ثابت |
| `اوث_بيرميسيونس_كاليندار_ريدونلي_SCOPE` | `auth.permissions.CALENDAR_READONLY_SCOPE` | ثابت |
| `اوث_بيرميسيونس_كاليندار_يفينتس_SCOPE` | `auth.permissions.CALENDAR_EVENTS_SCOPE` | ثابت |
| `اوث_بيرميسيونس_كوستوم_سيرتش_SCOPE` | `auth.permissions.CUSTOM_SEARCH_SCOPE` | ثابت |
| `اوث_بيرميسيونس_كونتاكتس_SCOPE` | `auth.permissions.CONTACTS_SCOPE` | ثابت |
| `اوث_بيرميسيونس_كونتاكتس_ريدونلي_SCOPE` | `auth.permissions.CONTACTS_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_CHAT_WRITE_SCOPE` | `auth.scopes.CHAT_WRITE_SCOPE` | ثابت |
| `اوث_سكوبيس_CHAT_ريدونلي_SCOPE` | `auth.scopes.CHAT_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_CHAT_سباسيس_SCOPE` | `auth.scopes.CHAT_SPACES_SCOPE` | ثابت |
| `اوث_سكوبيس_CHAT_سباسيس_ريدونلي_SCOPE` | `auth.scopes.CHAT_SPACES_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_CHAT_ميمبيرشيبس_ريدونلي_SCOPE` | `auth.scopes.CHAT_MEMBERSHIPS_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_DOCS_WRITE_SCOPE` | `auth.scopes.DOCS_WRITE_SCOPE` | ثابت |
| `اوث_سكوبيس_DOCS_ريدونلي_SCOPE` | `auth.scopes.DOCS_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_DRIVE_FILE_SCOPE` | `auth.scopes.DRIVE_FILE_SCOPE` | ثابت |
| `اوث_سكوبيس_DRIVE_SCOPE` | `auth.scopes.DRIVE_SCOPE` | ثابت |
| `اوث_سكوبيس_DRIVE_ريدونلي_SCOPE` | `auth.scopes.DRIVE_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_FORMS_BODY_SCOPE` | `auth.scopes.FORMS_BODY_SCOPE` | ثابت |
| `اوث_سكوبيس_FORMS_BODY_ريدونلي_SCOPE` | `auth.scopes.FORMS_BODY_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_FORMS_ريسبونسيس_ريدونلي_SCOPE` | `auth.scopes.FORMS_RESPONSES_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_GMAIL_SEND_SCOPE` | `auth.scopes.GMAIL_SEND_SCOPE` | ثابت |
| `اوث_سكوبيس_GMAIL_ريدونلي_SCOPE` | `auth.scopes.GMAIL_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_GMAIL_سيتينجس_BASIC_SCOPE` | `auth.scopes.GMAIL_SETTINGS_BASIC_SCOPE` | ثابت |
| `اوث_سكوبيس_GMAIL_كومبوس_SCOPE` | `auth.scopes.GMAIL_COMPOSE_SCOPE` | ثابت |
| `اوث_سكوبيس_GMAIL_لابيلس_SCOPE` | `auth.scopes.GMAIL_LABELS_SCOPE` | ثابت |
| `اوث_سكوبيس_GMAIL_موديفي_SCOPE` | `auth.scopes.GMAIL_MODIFY_SCOPE` | ثابت |
| `اوث_سكوبيس_TASKS_SCOPE` | `auth.scopes.TASKS_SCOPE` | ثابت |
| `اوث_سكوبيس_TASKS_ريدونلي_SCOPE` | `auth.scopes.TASKS_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_سكريبت_بروجيكتس_SCOPE` | `auth.scopes.SCRIPT_PROJECTS_SCOPE` | ثابت |
| `اوث_سكوبيس_سكريبت_بروجيكتس_ريدونلي_SCOPE` | `auth.scopes.SCRIPT_PROJECTS_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_سكريبت_بروسيسيس_ريدونلي_SCOPE` | `auth.scopes.SCRIPT_PROCESSES_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_سكريبت_ديبلويمينتس_SCOPE` | `auth.scopes.SCRIPT_DEPLOYMENTS_SCOPE` | ثابت |
| `اوث_سكوبيس_سكريبت_ديبلويمينتس_ريدونلي_SCOPE` | `auth.scopes.SCRIPT_DEPLOYMENTS_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_سكريبت_سكريبتاب_SCOPE` | `auth.scopes.SCRIPT_SCRIPTAPP_SCOPE` | ثابت |
| `اوث_سكوبيس_سكريبت_ميتريكس_SCOPE` | `auth.scopes.SCRIPT_METRICS_SCOPE` | ثابت |
| `اوث_سكوبيس_سكريبت_يكستيرنال_ريكويست_SCOPE` | `auth.scopes.SCRIPT_EXTERNAL_REQUEST_SCOPE` | ثابت |
| `اوث_سكوبيس_سليديس_SCOPE` | `auth.scopes.SLIDES_SCOPE` | ثابت |
| `اوث_سكوبيس_سليديس_ريدونلي_SCOPE` | `auth.scopes.SLIDES_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_شيتس_WRITE_SCOPE` | `auth.scopes.SHEETS_WRITE_SCOPE` | ثابت |
| `اوث_سكوبيس_شيتس_ريدونلي_SCOPE` | `auth.scopes.SHEETS_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_كاليندار_SCOPE` | `auth.scopes.CALENDAR_SCOPE` | ثابت |
| `اوث_سكوبيس_كاليندار_ريدونلي_SCOPE` | `auth.scopes.CALENDAR_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_كاليندار_يفينتس_SCOPE` | `auth.scopes.CALENDAR_EVENTS_SCOPE` | ثابت |
| `اوث_سكوبيس_كوستوم_سيرتش_SCOPE` | `auth.scopes.CUSTOM_SEARCH_SCOPE` | ثابت |
| `اوث_سكوبيس_كونتاكتس_SCOPE` | `auth.scopes.CONTACTS_SCOPE` | ثابت |
| `اوث_سكوبيس_كونتاكتس_ريدونلي_SCOPE` | `auth.scopes.CONTACTS_READONLY_SCOPE` | ثابت |
| `اوث_سكوبيس_وبينيد_SCOPE` | `auth.scopes.OPENID_SCOPE` | ثابت |
| `اوث_سكوبيس_وسيرينفو_EMAIL_SCOPE` | `auth.scopes.USERINFO_EMAIL_SCOPE` | ثابت |
| `اوث_سكوبيس_وسيرينفو_بروفيل_SCOPE` | `auth.scopes.USERINFO_PROFILE_SCOPE` | ثابت |
| `اوث_كريدينتيال_ستور_كريدينتيال_ستور_FILE_يكستينسيون` | `auth.credential_store.CredentialStore.FILE_EXTENSION` | ثابت |
| `اوث_وث_بروكسي_إعداد_MAX_OAUTH_TOKEN_يكسبيري_ثريشولد_ثوانٍ` | `auth.oauth_proxy_config.MAX_OAUTH_TOKEN_EXPIRY_THRESHOLD_SECONDS` | ثابت |
| `اوث_وث_بروكسي_إعداد_MAX_OAUTH_اكسيس_TOKEN_يكسبيري_ثوانٍ` | `auth.oauth_proxy_config.MAX_OAUTH_ACCESS_TOKEN_EXPIRY_SECONDS` | ثابت |
| `اوث_وث_بروكسي_إعداد_MAX_OAUTH_ريفريش_TOKEN_يكسبيري_ثوانٍ` | `auth.oauth_proxy_config.MAX_OAUTH_REFRESH_TOKEN_EXPIRY_SECONDS` | ثابت |
| `اوث_وث_بروكسي_إعداد_OAUTH_TOKEN_يكسبيري_ثريشولد_ENV` | `auth.oauth_proxy_config.OAUTH_TOKEN_EXPIRY_THRESHOLD_ENV` | ثابت |
| `اوث_وث_بروكسي_إعداد_OAUTH_اكسيس_TOKEN_يكسبيري_ENV` | `auth.oauth_proxy_config.OAUTH_ACCESS_TOKEN_EXPIRY_ENV` | ثابت |
| `اوث_وث_بروكسي_إعداد_OAUTH_جوجل_برومبت_ENV` | `auth.oauth_proxy_config.OAUTH_GOOGLE_PROMPT_ENV` | ثابت |
| `اوث_وث_بروكسي_إعداد_OAUTH_ريفريش_TOKEN_يكسبيري_ENV` | `auth.oauth_proxy_config.OAUTH_REFRESH_TOKEN_EXPIRY_ENV` | ثابت |
| `اوث_وث_بروكسي_إعداد_OAUTH_ريكوير_كونسينت_ENV` | `auth.oauth_proxy_config.OAUTH_REQUIRE_CONSENT_ENV` | ثابت |
