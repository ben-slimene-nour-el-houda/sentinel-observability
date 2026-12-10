# Presentation slide outline (~15 minutes + 5-minute live demo)

Owner per slide in brackets. Metrics marked *pending* come from the joint measurement session ([measurement-session.md](../measurement-session.md)).

1. **Title**: Sentinel, a polyglot NoSQL observability platform. Team, course, date. `[both]`
2. **Problem**: Microservices fail in ways a single signal cannot explain; metrics, traces, logs, and topology have fundamentally different shapes. `[Yesmine]`
3. **Architecture**: Two PCs over Tailscale; Demo → Collector → Kafka → Consumers → 4 NoSQL stores → Detector, Analyzer, Dashboard (diagram from [architecture.md](../architecture.md)). `[Nour]`
4. **Why four databases**: One engine per access pattern (Redis for hot state & series, MongoDB for documents/history/audit, Neo4j for topology, Elasticsearch for logs; [ADR 0001](../adr/0001-polyglot-persistence.md)). `[Nour]`
5. **Comparative study**: E1–E6 benchmark results, one chart per question ([benchmarks.md](../benchmarks.md)). `[Nour]`
6. **Detection**: Rolling 1 h z-score with warm-up and noise floors, low-volume error/latency rules, baseline exclusions, and Redis deduplication; KPI series chart with shaded incident window ([01-detection.md](01-detection.md)). `[Yesmine]`
7. **AI analysis**: 4-database evidence package → trust score (`0–100`) → bounded prompt → structured report with offline fallback; example live report ([02-ai-analysis.md](02-ai-analysis.md)). `[Yesmine]`
8. **Action engine & human in the loop**: Rule-based proposals, atomic action life cycle, MongoDB `audit` trail, and read-only viewer role ([03-action-engine.md](03-action-engine.md)). `[Yesmine]`
9. **Security**: Least-privilege database users/ACLs, automated Gate G1 permission tests, Tailscale ACLs, and documented limits (Neo4j Community) ([security.md](../security.md)). `[Nour]`
10. **Live demo** (5 minutes, [demo-script.md](../demo-script.md)). `[Yesmine presents, Nour monitors the data node]`
11. **Evaluation**: Recall, precision, time to detect, root-cause accuracy, remediation rate (*pending*), and per-scenario TTD chart ([05-evaluation.md](05-evaluation.md)). `[Yesmine]`
12. **Limits & future work**: Detection delay floor, fixed thresholds, no traffic seasonality, shared operator password, demo-specific flag rollback; future improvements (incident memory, natural-language queries). `[both]`
13. **Conclusion**: What works end-to-end, key measured findings, and next steps. `[both]`

**Backup slides**: [data-model.md](../data-model.md), [telemetry-formats.md](../telemetry-formats.md), recovery tests ([`benchmarks/recovery_test.py`](../../benchmarks/recovery_test.py)), and full scenario specification ([experiments.md](../experiments.md)).
