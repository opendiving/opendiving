# 04 — Solution strategy

OpenDiving pursues its quality goals through complementary strategies. Each
strategy describes a direction, not a mandate for a particular framework or
client implementation.

1. **Keep instances independent.** Preserve operator control, data portability
   and recoverable operation while allowing people to choose where and how they
   run an instance.
2. **Use explicit, evolvable boundaries.** Treat application interfaces, file
   formats, configuration and sharing capabilities as contracts that clients,
   integrations and operators can rely on.
3. **Design for people and collaboration.** Improve capture, import, review and
   sharing workflows while respecting consent, instance autonomy and the
   different devices people use.
4. **Evolve safely across components.** Consider durable data, compatibility,
   release and migration effects whenever a change crosses a component or
   operator boundary.
5. **Choose technology by outcome.** Evaluate client, storage and deployment
   approaches against the quality goals and constraints, including their
   migration and maintenance costs.

The proposed decision to define shared client boundaries before choosing a
technology intended to span several clients is recorded in
[Define shared boundaries before selecting client technology](adr/engineering-practices/define-shared-boundaries-before-selecting-client-technology.md).
