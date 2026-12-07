# B4U feature illustrations

Created and integrated 35 individual feature illustrations across 13 product categories. All images were generated with native ImageGen. The workflow builder illustration is the shared style reference. The manifest contains each feature assignment, generation prompt, alt text, original render dimensions, and verification status.

The WebP files total 3.00 MB (2,999,214 bytes). Every image is 1600 × 1200 pixels.
Twelve images compress to less than 80 KB. All 35 are under 200 KB.

## Website integration

- `src/lib/registry/features.ts` and `src/lib/registry/types.ts` define image paths and descriptive alt text.
- `src/components/public/feature-illustration.tsx` renders the images with responsive Next.js sizing, lazy loading, and a reserved 4:3 layout.
- `src/components/public/features-directory.tsx` and `src/app/features/[slug]/page.tsx` display the imagery above the existing capability text.
- The catalogue remains at 23 Available Now, 4 Coming Soon, and 8 Planned features. The brief and the catalogue agree on individual availability.

## Verification

- All 35 artwork files visually reviewed, decoded, checked for unique file content, and matched to the feature registry.
- Playwright checked the directory at 1440, 820, and 390 pixels, with 3, 2, and 1 columns respectively. It verified lazy loading, alt text, all 35 assets, product and availability filters, search, and module pages. The tested pages had no JavaScript errors, image failures, or horizontal overflow.
- Production build, TypeScript, scoped ESLint, and registry tests passed.
- All edits are local.

## Assets

| No. | Existing feature | WebP path | Bytes | Availability |
|---:|---|---|---:|---|
| 1 | WhatsApp Business Cloud API | `/images/features/connect/whatsapp-cloud-api.webp` | 87,786 | Available Now |
| 2 | Interactive Buttons & List Messages | `/images/features/connect/interactive-buttons-list-messages.webp` | 98,982 | Available Now |
| 3 | Media & Document Messaging | `/images/features/connect/media-document-messaging.webp` | 92,718 | Available Now |
| 4 | Instagram DM, Messenger, Telegram, Email, SMS, RCS & Webchat | `/images/features/connect/omnichannel-messaging.webp` | 82,018 | Planned |
| 5 | Native Meta WhatsApp Flows | `/images/features/connect/native-whatsapp-flows.webp` | 113,970 | Coming Soon |
| 6 | Multi-Agent Real-Time Inbox | `/images/features/inbox/multi-agent-inbox.webp` | 78,978 | Available Now |
| 7 | Conversation Assignment, Labels & Internal Notes | `/images/features/inbox/conversation-assignment-labels-notes.webp` | 70,746 | Available Now |
| 8 | Quick Replies & Canned Responses | `/images/features/inbox/quick-replies.webp` | 63,478 | Available Now |
| 9 | AI Reply Drafts & Human Handover | `/images/features/inbox/ai-reply-drafts-handover.webp` | 65,038 | Available Now |
| 10 | Auto-Translation, Voice Transcription, Sentiment & SLA Monitoring | `/images/features/inbox/translation-transcription-sentiment-sla.webp` | 71,718 | Planned |
| 11 | AI Support, Sales & Lead Qualification Agents | `/images/features/ai/ai-support-sales-agents.webp` | 80,134 | Available Now |
| 12 | Knowledge Base & Guardrails | `/images/features/ai/ai-knowledge-base-guardrails.webp` | 76,194 | Available Now |
| 13 | Agent Testing Playground & Token Usage Monitoring | `/images/features/ai/ai-testing-token-monitoring.webp` | 79,372 | Available Now |
| 14 | Website Crawling, PDF Ingestion & AI Voice Agents | `/images/features/ai/website-crawling-pdf-voice-ai.webp` | 76,214 | Coming Soon |
| 15 | Visual Drag-and-Drop Workflow Builder | `/images/features/flow/visual-workflow-builder.webp` | 83,030 | Available Now |
| 16 | Event Automations, Cron Triggers & Execution Logs | `/images/features/flow/scheduled-event-automations.webp` | 79,470 | Available Now |
| 17 | Natural Language Workflow Generation & Version History | `/images/features/flow/natural-language-workflow-generation.webp` | 77,944 | Planned |
| 18 | Shopify, WooCommerce & Wix Store Sync | `/images/features/commerce/ecommerce-store-sync.webp` | 81,108 | Coming Soon |
| 19 | Abandoned Cart Recovery & COD-to-Prepaid Conversion | `/images/features/commerce/abandoned-cart-recovery.webp` | 73,550 | Coming Soon |
| 20 | Stripe Wallet Top-Up & Webhook Verification | `/images/features/pay/stripe-wallet-topup.webp` | 89,478 | Available Now |
| 21 | In-Chat Payment Links & Multi-Gateway Automation | `/images/features/pay/payment-links-multi-gateway.webp` | 92,234 | Planned |
| 22 | Centralized Contacts, Custom Fields & Deduplication | `/images/features/crm/centralized-contacts-management.webp` | 79,752 | Available Now |
| 23 | Lead Management & Visual Kanban Pipelines | `/images/features/crm/crm-kanban-sales-pipeline.webp` | 88,784 | Available Now |
| 24 | Opt-Out & Broadcast Exclusion Management | `/images/features/crm/opt-out-consent-management.webp` | 86,334 | Available Now |
| 25 | WhatsApp Broadcasts & Scheduled Campaigns | `/images/features/campaigns/whatsapp-broadcast-campaigns.webp` | 97,300 | Available Now |
| 26 | Meta Template Lifecycle & AI Template Drafting | `/images/features/campaigns/ai-message-template-management.webp` | 94,520 | Available Now |
| 27 | Real-Time Messaging, Campaign & AI Analytics | `/images/features/analytics/realtime-messaging-analytics.webp` | 102,810 | Available Now |
| 28 | Revenue Attribution, ROI & Automated PDF/CSV Reports | `/images/features/analytics/revenue-roi-reporting.webp` | 94,164 | Planned |
| 29 | Appointment Scheduling, Google Calendar Sync & QR Tickets | `/images/features/booking/appointment-booking-calendar-sync.webp` | 103,630 | Planned |
| 30 | WhatsApp Click-to-Chat Link & QR Code Generator | `/images/features/growth-tools/whatsapp-link-qr-generator.webp` | 96,982 | Available Now |
| 31 | Website Chat Widgets, Lead Popups & Click-to-WhatsApp Ads | `/images/features/growth-tools/website-chat-lead-generation.webp` | 82,654 | Planned |
| 32 | Versioned REST API, Scoped Keys & Signed Webhooks | `/images/features/developers/rest-api-webhooks.webp` | 89,586 | Available Now |
| 33 | Model Context Protocol (MCP) Server | `/images/features/developers/mcp-server-integration.webp` | 82,232 | Available Now |
| 34 | Multi-Workspace Isolation, RBAC & Team Invitations | `/images/features/enterprise/multi-workspace-role-management.webp` | 92,238 | Available Now |
| 35 | White-Label Branding, Custom Domains & Enterprise SSO | `/images/features/enterprise/white-label-enterprise-sso.webp` | 94,068 | Planned |

No illustrations are pending.
