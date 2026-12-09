# syntax=docker/dockerfile:1 # renovate: ignore
# Throwaway agent image for TestGuestGitConfigInjectionInert (§6.7, §10 finding #2): a NON-ROOT
# image whose entrypoint writes a git-config/attributes injection into the writable
# /workspace/.git, attempting the container->guest-root escape that patch.SetupPatchGit's
# root-only patchgit snapshot is meant to neutralize. Alpine gives a small image with a shell +
# coreutils (same shape as ../krayt-ask-probe).
FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

# Non-root user (uid 1000) -- required by the KRAYT_GITCONFIG_IMAGE contract (HUMAN_TODO.md) and
# by withEnforceNonRoot (§8.2); the escape being probed is specifically
# container(non-root) -> guest-agent(root).
RUN adduser -D -u 1000 agent

COPY --chmod=0755 entrypoint.sh /usr/local/bin/gitconfig-probe

USER agent
ENTRYPOINT ["gitconfig-probe"]
