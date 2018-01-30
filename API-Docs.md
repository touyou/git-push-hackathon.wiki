# Type別要素
## IssueComment, Issues

- actor
- created_at
- id
- org
- payload
- public
- repo
- type

## PushEvent

- actor
- created_at
- id
- org
- payload
- public
- repo
- type

## WatchEvent == star？

- actor
- created_at
- id
- org
- payload
- public
- repo
- type

## CreateEvent

- actor
- created_at
- id
- payload
- public
- repo
- type

# 要素内要素一覧
## actor ... Eventを起こした人

- avatar_url
- display_login
- gravatar_id
- id
- login
- url ... user情報のAPI URL

## org ... Eventに関するOrganization

- avatar_url
- gravatar_id
- id
- login
- url

## payload(issue)

- action = created, opened
- comment
  - author_association
  - body
  - created_at
  - html_url
  - id
  - issue_url
  - updated_at
  - url
  - user
- issue
  - assignee
  - assignees
  - author_association
  - body
  - closed_at
  - comments
  - comments_url
  - created_at
  - events_url
  - html_url
  - id
  - labels
    - color
    - default
    - id
    - name
    - url
  - labels_url
  - locked
  - milestone
  - number
  - repository_url
  - state
  - title
  - updated_at
  - url

## payload(push)

- before ... その前のコミットID？
- commits
- distinct_size
- head
- push_id
- ref
- size

## payload(watch)

- action ... started

## payload(create)

- description
- master_branch
- pusher_type
- ref
- ref_type

## commit

- author
  - email
  - name
- distinct
- message
- sha
- url

## user

- avatar_url
- events_url
- followers_url
- following_url
- gists_url
- gravatar_id
- html_url
- id
- login
- organizations_url
- received_events_url
- repos_url
- site_admin
- starred_url
- subscriptions_url
- type ... User
- url

## repo

- id
- name
- url