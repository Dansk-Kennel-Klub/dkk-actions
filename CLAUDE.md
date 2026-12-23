# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Reusable GitHub Actions workflows for the Dansk-Kennel-Klub repositories. The other repos call them with
`uses: Dansk-Kennel-Klub/dkk-actions/.github/workflows/<file>@main`, so a change on `main` takes effect everywhere at once.

**This repo is public.** No host names, account ids, security group ids, IP addresses or customer data: the callers pass them in.

## Workflows

| File | What |
|---|---|
| `maven-build.yml` | Builds a Maven project |
| `maven-release.yml` | Makes a release and publishes it to GitHub Packages |
| `deploy-spring-boot.yml` | Builds and deploys a standalone Spring Boot app (systemd, `java -jar`) |
| `deploy-jetty-ec2.yml` | Deploys a WAR to Jetty from a GitHub-hosted runner, for apps that are not standalone |
| `deploy-jetty.yml` | The older Jetty deploy, on a self-hosted runner |

`deploy-spring-boot.yml` takes `application-<environment>.yml` from the calling repo, replaces `${NAME}` with the secret of the same
name, and stops if one is missing. The comment at the top of the file shows how to call it.

## Conventions

- Inputs are used by many repos: add new ones with a default, and do not rename or remove existing ones without updating the callers.
- Never print secrets or the finished `application.yml` in the log.
- There are no tests. Try a change from a branch by letting one caller use `@<branch>`.
- Commit messages and PRs in English.
