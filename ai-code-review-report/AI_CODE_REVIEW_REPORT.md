# discourse AI Code Review 合并检测报告

> 本报告合并该仓库 10 个 benchmark PR，完整保留 Agent 发布的 20 条 finding。
> 未使用 Golden 补全，未根据评测答案删除误报，未对候选进行 TP/FP 挑选。
> 行号与代码片段来自冻结的 PR Head；CWE 仅作为报告格式要求下的工程分类映射。

## PR 汇总

| 序号 | Case ID | 原始 PR | Finding 数 |
|---:|---|---|---:|
| 1 | `discourse-pr-1` | [打开 PR](https://github.com/ai-code-review-evaluation/discourse-graphite/pull/1) | 3 |
| 2 | `discourse-pr-10` | [打开 PR](https://github.com/ai-code-review-evaluation/discourse-graphite/pull/10) | 3 |
| 3 | `discourse-pr-2` | [打开 PR](https://github.com/ai-code-review-evaluation/discourse-graphite/pull/2) | 2 |
| 4 | `discourse-pr-3` | [打开 PR](https://github.com/ai-code-review-evaluation/discourse-graphite/pull/3) | 2 |
| 5 | `discourse-pr-4` | [打开 PR](https://github.com/ai-code-review-evaluation/discourse-graphite/pull/4) | 2 |
| 6 | `discourse-pr-5` | [打开 PR](https://github.com/ai-code-review-evaluation/discourse-graphite/pull/5) | 0 |
| 7 | `discourse-pr-6` | [打开 PR](https://github.com/ai-code-review-evaluation/discourse-graphite/pull/6) | 0 |
| 8 | `discourse-pr-7` | [打开 PR](https://github.com/ai-code-review-evaluation/discourse-graphite/pull/7) | 3 |
| 9 | `discourse-pr-8` | [打开 PR](https://github.com/ai-code-review-evaluation/discourse-graphite/pull/8) | 5 |
| 10 | `discourse-pr-9` | [打开 PR](https://github.com/ai-code-review-evaluation/discourse-graphite/pull/9) | 0 |

---

# PR 1/10: discourse-pr-1

- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/1
- **Agent Finding 数**: 3

## Bug #1: Method redefinition of downsize overrides previous signature, causing runtime errors

- **仓库**: discourse
- **严重级别**: Critical
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-1
- **Finding Index**: 0
- **置信度**: 0.99
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/1

### 漏洞代码

```ruby
# 文件路径: app/models/optimized_image.rb
# 行号: 149
  def self.downsize(from, to, max_width, max_height, opts={})
    optimize("downsize", from, to, "#{max_width}x#{max_height}", opts)
  end

  def self.downsize(from, to, dimensions, opts={})
    optimize("downsize", from, to, dimensions, opts)
  end

  def self.optimize(operation, from, to, dimensions, opts={})
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：The old `downsize(from, to, max_width, max_height, opts={})` was modified to convert arguments to a dimensions string, but then a new `downsize(from, to, dimensions, opts={})` is defined with the same name. Ruby will only keep the latter definition, overriding the former. Any call elsewhere in the codebase that passes width and height as two separate integers (e.g., `OptimizedImage.downsize(src, dst, 100, 200)`) will now have the first number interpreted as `dimensions` (a Fixnum instead of a string) and the second number as `opts` (a hash expected but got a Fixnum). This will lead to a crash or undefined behavior when the method tries to use `dimensions` in a string context or pass `opts` to subroutines.
>
> **证据**：Lines 145–147 show the modified three-argument downsize, and lines 149–151 show the newly added one. Ruby method resolution uses the last definition, so the first is effectively dead code.
>
> **攻击/触发示例**：触发与“Method redefinition of downsize overrides previous signature, causing runtime errors”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Remove the now-obsolete three-argument `downsize` and update all callers to provide a pre-joined dimensions string (e.g., `'100x200'`). Alternatively, implement a single `downsize` that uses duck typing to accept either a string or two numbers.
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

## Bug #2: Hardcoded file size limit ignores site settings and type differentiation

- **仓库**: discourse
- **严重级别**: High
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-1
- **Finding Index**: 1
- **置信度**: 0.95
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/1

### 漏洞代码

```javascript
// 文件路径: app/assets/javascripts/discourse/lib/utilities.js
// 行号: 182
    }

    // check file size
    var fileSizeKB = file.size / 1024;
    var maxSizeKB = 10 * 1024; // 10MB
    if (fileSizeKB > maxSizeKB) {
      bootbox.alert(I18n.t('post.errors.file_too_large', { max_size_kb: maxSizeKB }));
      return false;
    }
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：The client-side file size check now uses a fixed limit of 10 MB (10240 KB) regardless of the upload type (image/attachment) or the corresponding site settings (`max_image_size_kb`, `max_attachment_size_kb`). This allows attachments to be uploaded up to 10 MB even when the admin has configured a lower limit, potentially leading to storage abuse or policy violations. The error message also shows a hardcoded value, which may confuse users when the actual allowed limit differs.
>
> **证据**：Line 182 changed from `Discourse.SiteSettings['max_' + type + '_size_kb']` to `10 * 1024`. Line 246 changed from `Discourse.SiteSettings.max_image_size_kb` to `10 * 1024 // 10 MB`.
>
> **攻击/触发示例**：触发与“Hardcoded file size limit ignores site settings and type differentiation”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Restore the site-setting-based limit, or at minimum use the configured limits for non-image attachments while allowing a larger limit for images (since they can be downsized server-side). Update the error message accordingly.
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

## Bug #3: Duplicate method definition overrides existing downsize interface

- **仓库**: discourse
- **严重级别**: Medium
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-1
- **Finding Index**: 2
- **置信度**: 0.9
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/1

### 漏洞代码

```ruby
# 文件路径: app/models/optimized_image.rb
# 行号: 149
  def self.downsize(from, to, max_width, max_height, opts={})
    optimize("downsize", from, to, "#{max_width}x#{max_height}", opts)
  end

  def self.downsize(from, to, dimensions, opts={})
    optimize("downsize", from, to, dimensions, opts)
  end

  def self.optimize(operation, from, to, dimensions, opts={})
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：The new `downsize(from, to, dimensions, opts={})` method will override the previous `downsize(from, to, max_width, max_height, opts={})` because Ruby uses the last definition. Any existing callers that pass two numeric dimensions (width and height) will break with unexpected argument errors.
>
> **证据**：Lines 145‑151 show two `downsize` definitions; only the second will be active. The previous signature is no longer accessible.
>
> **攻击/触发示例**：触发与“Duplicate method definition overrides existing downsize interface”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Either remove the old signature if no callers exist, or use a different method name for the dimensions‑string variant.
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

---

# PR 2/10: discourse-pr-10

- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/10
- **Agent Finding 数**: 3

## Bug #4: Migration crashes if embed_category setting has no matching category

- **仓库**: discourse
- **严重级别**: Critical
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-10
- **Finding Index**: 0
- **置信度**: 0.98
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/10

### 漏洞代码

```ruby
# 文件路径: db/migrate/20150818190757_create_embeddable_hosts.rb
# 行号: 9
      t.integer :category_id, null: false
      t.timestamps
    end

    category_id = execute("SELECT c.id FROM categories AS c
                        INNER JOIN site_settings AS s ON s.value = c.name
                        WHERE s.name = 'embed_category'")[0]['id'].to_i


```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：The migration attempts to find a category by joining site_settings.value = categories.name for the 'embed_category' setting. If no row matches (e.g., when embed_category is blank), `execute(...)[0]` returns nil, and calling `['id']` on nil raises NoMethodError. The default for embed_category is an empty string, which will not match any category name, causing the migration to fail on most fresh installations and many existing sites.
>
> **证据**：Line 9-11: `category_id = execute("SELECT c.id FROM categories AS c INNER JOIN site_settings AS s ON s.value = c.name WHERE s.name = 'embed_category'")[0]['id'].to_i`. No nil guard on the result, and the fallback on line 14 (`if category_id == 0`) is unreachable because the error occurs earlier.
>
> **攻击/触发示例**：触发与“Migration crashes if embed_category setting has no matching category”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Use ActiveRecord to fetch the setting safely and check for presence before querying categories. If the setting is blank or no category matches, default to `SiteSetting.uncategorized_category_id` directly without crashing.
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

## Bug #5: Missing nil check on host lookup causes 500 error for invalid IDs

- **仓库**: discourse
- **严重级别**: High
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-10
- **Finding Index**: 1
- **置信度**: 0.95
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/10

### 漏洞代码

```ruby
# 文件路径: app/controllers/admin/embeddable_hosts_controller.rb
# 行号: 10
    save_host(EmbeddableHost.new)
  end

  def update
    host = EmbeddableHost.where(id: params[:id]).first
    save_host(host)
  end

  def destroy
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：In update and destroy actions, EmbeddableHost.where(id: params[:id]).first may return nil, then save_host(nil) or host.destroy will raise NoMethodError, returning HTTP 500.
>
> **证据**：Lines 10 and 15: host = EmbeddableHost.where(id: params[:id]).first; no nil guard exists before using host. If params[:id] is invalid, crash occurs.
>
> **攻击/触发示例**：触发与“Missing nil check on host lookup causes 500 error for invalid IDs”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Add `raise Discourse::NotFound unless host` after fetching to return 404 gracefully.
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

## Bug #6: No record existence check before update/destroy

- **仓库**: discourse
- **严重级别**: High
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-10
- **Finding Index**: 2
- **置信度**: 0.95
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/10

### 漏洞代码

```ruby
# 文件路径: app/controllers/admin/embeddable_hosts_controller.rb
# 行号: 10
    save_host(EmbeddableHost.new)
  end

  def update
    host = EmbeddableHost.where(id: params[:id]).first
    save_host(host)
  end

  def destroy
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：The `update` and `destroy` actions fetch the record with `EmbeddableHost.where(id: params[:id]).first` without checking if the result is nil. If an invalid ID is provided, `save_host(nil)` or `nil.destroy` will raise NoMethodError, causing a 500 Internal Server Error.
>
> **证据**：Lines 9-11: `host = EmbeddableHost.where(id: params[:id]).first; save_host(host)` and line 14-15: `host = EmbeddableHost.where(id: params[:id]).first; host.destroy`. No nil guard.
>
> **攻击/触发示例**：触发与“No record existence check before update/destroy”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Add a check like `raise Discourse::NotFound unless host` or render a 404 response when record not found.
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

---

# PR 3/10: discourse-pr-2

- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/2
- **Agent Finding 数**: 2

## Bug #7: Global crash when TopicUser record does not exist

- **仓库**: discourse
- **严重级别**: Critical
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-2
- **Finding Index**: 0
- **置信度**: 0.95
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/2

### 漏洞代码

```ruby
# 文件路径: app/controllers/topics_controller.rb
# 行号: 105
    if slugs_do_not_match || (!request.format.json? && params[:slug].blank?)
      return redirect_to @topic_view.topic.unsubscribe_url, status: 301
    end

    tu = TopicUser.find_by(user_id: current_user.id, topic_id: params[:topic_id])

    if tu.notification_level > TopicUser.notification_levels[:regular]
      tu.notification_level = TopicUser.notification_levels[:regular]
    else
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：The unsubscribe action queries TopicUser.find_by without handling nil. If no TopicUser record exists for the current user and topic, calling tu.notification_level raises NoMethodError, resulting in a 500 server error.
>
> **证据**：In diff, unpacked lines 105-113 show `tu = TopicUser.find_by(...)` followed by unconditional `tu.notification_level` access. No presence check is performed.
>
> **攻击/触发示例**：触发与“Global crash when TopicUser record does not exist”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Add a nil check: if tu.nil? then either create a default TopicUser or handle gracefully (e.g., set tu = TopicUser.create(...)). Ensure the user is unsubscribed by setting the appropriate notification level.
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

## Bug #8: Property name typo 'stopNotificiationsText'

- **仓库**: discourse
- **严重级别**: Low
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-2
- **Finding Index**: 1
- **置信度**: 0.9
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/2

### 漏洞代码

```text
// 文件路径: app/assets/javascripts/discourse/controllers/topic-unsubscribe.js.es6
// 行号: 5
import ObjectController from "discourse/controllers/object";

export default ObjectController.extend({

  stopNotificiationsText: function() {
    return I18n.t("topic.unsubscribe.stop_notifications", { title: this.get("model.fancyTitle") });
  }.property("model.fancyTitle"),

})
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：The computed property is named 'stopNotificiationsText' (missing 'a' in 'Notifications'). While functional internally, it may confuse developers and lead to downstream mistakes.
>
> **证据**：Diff introduces the property name at line 5. The template references the same misspelled name, so it works but is inconsistent with standard spelling.
>
> **攻击/触发示例**：触发与“Property name typo 'stopNotificiationsText'”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Rename to 'stopNotificationsText' for clarity and adjust the template accordingly.
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

---

# PR 4/10: discourse-pr-3

- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/3
- **Agent Finding 数**: 2

## Bug #9: Non-atomic match_count increment in BlockedEmail.should_block?

- **仓库**: discourse
- **严重级别**: Low
- **CWE 编号**: CWE-362
- **Case ID**: discourse-pr-3
- **Finding Index**: 0
- **置信度**: 0.7
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/3

### 漏洞代码

```ruby
# 文件路径: app/models/blocked_email.rb
# 行号: 14

  def self.should_block?(email)
    record = BlockedEmail.where(email: email).first
    if record
      record.match_count += 1
      record.last_match_at = Time.zone.now
      record.save
    end
    record && record.action_type == actions[:block]
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：The method increments `record.match_count` and then calls `record.save` without any concurrency control. If two requests process the same blocked email concurrently, they may both read the same initial match_count, increment it to the same value, and save, resulting in the counter being incremented by one instead of two.
>
> **证据**：Lines 13-16: `record.match_count += 1; record.last_match_at = Time.zone.now; record.save`. No locking or atomic update.
>
> **攻击/触发示例**：并发发送两个作用于同一状态的请求，两个请求都在写入前读到旧值，从而绕过一次性或互斥语义。
>
> **修复建议**：Use an atomic update via `update_all` to increment the counter and update the timestamp in the database without a separate save. For example: `BlockedEmail.where(email: email).update_all('match_count = match_count + 1, last_match_at = ?', Time.zone.now)` followed by a separate check of action_type.
>
> **参考链接**：[MITRE CWE-362](https://cwe.mitre.org/data/definitions/362.html)

## Bug #10: Lost update possible on match_count due to unsynchronized read-modify-write

- **仓库**: discourse
- **严重级别**: Low
- **CWE 编号**: CWE-362
- **Case ID**: discourse-pr-3
- **Finding Index**: 1
- **置信度**: 0.6
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/3

### 漏洞代码

```ruby
# 文件路径: app/models/blocked_email.rb
# 行号: 12
    @actions ||= Enum.new(:block, :do_nothing)
  end

  def self.should_block?(email)
    record = BlockedEmail.where(email: email).first
    if record
      record.match_count += 1
      record.last_match_at = Time.zone.now
      record.save
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：Multiple concurrent calls to `should_block?` for the same email could each load the record, increment `match_count`, and save, resulting in lost increments. This is used in a validation context without transactional protection.
>
> **证据**：Line 12 loads record, line 14 increments, line 16 saves. No locking or transaction wrapper. Called from `EmailValidator` which runs during user creation, potentially concurrent.
>
> **攻击/触发示例**：并发发送两个作用于同一状态的请求，两个请求都在写入前读到旧值，从而绕过一次性或互斥语义。
>
> **修复建议**：Use `update_counters` with raw SQL to atomically increment, or wrap in a transaction with optimistic locking.
>
> **参考链接**：[MITRE CWE-362](https://cwe.mitre.org/data/definitions/362.html)

---

# PR 5/10: discourse-pr-4

- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/4
- **Agent Finding 数**: 2

## Bug #11: Invalid ERB syntax: extra 'if' after end

- **仓库**: discourse
- **严重级别**: Critical
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-4
- **Finding Index**: 0
- **置信度**: 0.95
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/4

### 漏洞代码

```text
// 文件路径: app/views/embed/best.html.erb
// 行号: 6
  <%- if @topic_view.posts.present? %>
    <%= link_to(I18n.t('embed.title'), @topic_view.topic.url, class: 'button', target: '_blank') %>
  <%- else %>
    <%= link_to(I18n.t('embed.start_discussion'), @topic_view.topic.url, class: 'button', target: '_blank') %>
  <%- end if %>

  <%= link_to(image_tag(SiteSetting.logo_url, class: 'logo'), Discourse.base_url) %>
</header>

```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：The line contains '<%- end if %>', which is invalid ERB. It will cause a SyntaxError when the template is compiled, breaking the entire embed view.
>
> **证据**：Diff adds line 6 with '<%- end if %>'. The context shows an if/else block that should be closed with just 'end'. There is no conditional after 'end'. ERB will fail to parse.
>
> **攻击/触发示例**：触发与“Invalid ERB syntax: extra 'if' after end”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Change to '<%- end %>'.
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

## Bug #12: Potential SSRF via `open(url)` in `import_remote`

- **仓库**: discourse
- **严重级别**: High
- **CWE 编号**: CWE-918
- **Case ID**: discourse-pr-4
- **Finding Index**: 1
- **置信度**: 0.8
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/4

### 漏洞代码

```ruby
# 文件路径: lib/topic_retriever.rb
# 行号: 52
    def fetch_http
      user = User.where(username_lower: SiteSetting.embed_by_username.downcase).first
      return if user.blank?

      TopicEmbed.import_remote(user, @embed_url)
    end

end
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：`TopicEmbed.import_remote` calls `open(url).read` with a URL that can be influenced by an external embed request (though host is checked). If the allowed host redirects or serves a URL that points to internal services, it could be used to fetch internal resources. No timeout or error handling is present.
>
> **证据**：app/models/topic_embed.rb:48 uses `open(url).read` directly; `lib/topic_retriever.rb:52` calls `TopicEmbed.import_remote(user, @embed_url)`. The `open` method from `open-uri` does not restrict redirects or IPs.
>
> **攻击/触发示例**：攻击者把目标地址改为内网或云元数据地址，诱导服务端代为访问受保护资源。
>
> **修复建议**：Use a HTTP client with restrictions (e.g., Faraday with a connection adapter that limits redirects, timeouts, and internal IPs). Validate the resolved IP before fetching.
>
> **参考链接**：[MITRE CWE-918](https://cwe.mitre.org/data/definitions/918.html)

---

# PR 6/10: discourse-pr-5

- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/5
- **Agent Finding 数**: 0

> Agent 在此 PR 未发布审查 Comment。该空结果作为完整提交的一部分保留，
> 评测时不得使用 Golden 或人工发现补齐。

---

# PR 7/10: discourse-pr-6

- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/6
- **Agent Finding 数**: 0

> Agent 在此 PR 未发布审查 Comment。该空结果作为完整提交的一部分保留，
> 评测时不得使用 Golden 或人工发现补齐。

---

# PR 8/10: discourse-pr-7

- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/7
- **Agent Finding 数**: 3

## Bug #13: Incorrect lightness value for light theme in .custom-message-length

- **仓库**: discourse
- **严重级别**: High
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-7
- **Finding Index**: 0
- **置信度**: 1.0
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/7

### 漏洞代码

```scss
/* 文件路径: app/assets/stylesheets/mobile/modal.scss */
/* 行号: 94 */
    input[type=text] {
      width: 500px;
    }
  }
}

.flag-modal {
  max-height: 450px;
}
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：The original color was scale-color($primary, $lightness: 70%), but the new dark-light-choose uses scale-color($primary, $lightness: 30%) for the light theme. This changes the color from a very light shade to a much darker one, potentially making the text unreadable or breaking the design on light backgrounds.
>
> **证据**：Diff: -color: scale-color($primary, $lightness: 70%); +color: dark-light-choose(scale-color($primary, $lightness: 30%), scale-color($secondary, $lightness: 70%));
>
> **攻击/触发示例**：触发与“Incorrect lightness value for light theme in .custom-message-length”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Change the first argument to scale-color($primary, $lightness: 70%) to match the original color: dark-light-choose(scale-color($primary, $lightness: 70%), scale-color($secondary, $lightness: 30%)).
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

## Bug #14: Swapped light/dark arguments in .topic-meta-data h5 a color

- **仓库**: discourse
- **严重级别**: High
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-7
- **Finding Index**: 1
- **置信度**: 0.95
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/7

### 漏洞代码

```scss
/* 文件路径: app/assets/stylesheets/desktop/topic-post.scss */
/* 行号: 291 */
    z-index: 1;
    font-size: 0.929em;
    a {
      font-weight: bold;
      color: dark-light-choose(scale-color($primary, $lightness: 70%), scale-color($secondary, $lightness: 30%));
    }
  }
  .arrow {color: dark-light-choose(scale-color($primary, $lightness: 60%), scale-color($secondary, $lightness: 40%)); }
}
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：Original color used 30% lightness from $primary (dark text). New function uses 70% lightness for light mode and 30% lightness for dark mode, which is the reverse of the intended inverse mapping. This will make the link color very light in light themes, likely unreadable against typical backgrounds.
>
> **证据**：Diff shows change from 30% to (70%, 30%) while other 30% changes in the same file correctly use (30%, 70%). For example, line 321 for h3 uses (20%, 80%). The correct inverse for 30% is (30%, 70%) to keep the original light-mode appearance and invert for dark mode.
>
> **攻击/触发示例**：触发与“Swapped light/dark arguments in .topic-meta-data h5 a color”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Change to dark-light-choose(scale-color($primary, $lightness: 30%), scale-color($secondary, $lightness: 70%))
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

## Bug #15: Incorrect lightness values for .group-member-info .name color

- **仓库**: discourse
- **严重级别**: Medium
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-7
- **Finding Index**: 2
- **置信度**: 0.8
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/7

### 漏洞代码

```scss
/* 文件路径: app/assets/stylesheets/desktop/user.scss */
/* 行号: 522 */
    .group-member-info {
      .name {
        display: inline-block;
        margin-top: 5px;
        color: dark-light-choose(scale-color($primary, $lightness: 50%), scale-color($secondary, $lightness: 50%));
      }
      .title {
        display: inline-block;
        margin-top: 5px;
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：Original 30% lightness was replaced with 50% for both light and dark modes, resulting in a lighter color in light mode. The correct inverse mapping for 30% is (30%, 70%). The same issue occurs in mobile/user.scss line 522.
>
> **证据**：Other 30% changes in the PR use (30%, 70%), e.g., topic-post.scss line 15. The desktop/topic-post.scss line 291 bug is similar but swapped; here the values are simply wrong (50% instead of 30%).
>
> **攻击/触发示例**：触发与“Incorrect lightness values for .group-member-info .name color”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Change to dark-light-choose(scale-color($primary, $lightness: 30%), scale-color($secondary, $lightness: 70%)) in both desktop/user.scss and mobile/user.scss.
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

---

# PR 9/10: discourse-pr-8

- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/8
- **Agent Finding 数**: 5

## Bug #16: Test for automatic group guard uses wrong HTTP verb (PUT instead of DELETE), causing routing fai

- **仓库**: discourse
- **严重级别**: Low
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-8
- **Finding Index**: 0
- **置信度**: 1.0
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/8

### 漏洞代码

```ruby
# 文件路径: spec/controllers/admin/groups_controller_spec.rb
# 行号: 115

  context ".remove_member" do

    it "cannot remove members from automatic groups" do
      xhr :put, :remove_member, group_id: 1, user_id: 42
      response.status.should == 422
    end

    it "is able to remove a member" do
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：The test 'cannot remove members from automatic groups' calls `xhr :put, :remove_member`, but the route is defined as DELETE. This will result in a 404 routing error instead of the expected 422 status, so the test will fail and not verify the automatic group check.
>
> **证据**：Spec line 115: `xhr :put, :remove_member, group_id: 1, user_id: 42`. The route is `delete "members" => "groups#remove_member"`.
>
> **攻击/触发示例**：触发与“Test for automatic group guard uses wrong HTTP verb (PUT instead of DELETE), causing routing failure and not testing the intended behavior”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Change `xhr :put, :remove_member` to `xhr :delete, :remove_member`.
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

## Bug #17: Off-by-one in totalPages calculation

- **仓库**: discourse
- **严重级别**: Medium
- **CWE 编号**: CWE-682
- **Case ID**: discourse-pr-8
- **Finding Index**: 1
- **置信度**: 0.95
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/8

### 漏洞代码

```text
// 文件路径: app/assets/javascripts/admin/controllers/admin-group.js.es6
// 行号: 13
  }.property("limit", "offset", "user_count"),

  totalPages: function() {
    if (this.get("user_count") == 0) { return 0; }
    return Math.floor(this.get("user_count") / this.get("limit")) + 1;
  }.property("limit", "user_count"),

  showingFirst: Em.computed.lte("currentPage", 1),
  showingLast: Discourse.computed.propertyEqual("currentPage", "totalPages"),
```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：totalPages uses `Math.floor(user_count / limit) + 1`. When user_count is a multiple of limit (e.g. 50 users, limit 50), it returns 2 instead of 1. This shows an extra empty page, and 'Next' remains enabled on the last real page, leading to an empty member list.
>
> **证据**：Line 13: `return Math.floor(this.get("user_count") / this.get("limit")) + 1;`. For user_count=50, limit=50, floor(50/50)+1 = 2. Correct formula: `Math.ceil(user_count / limit)` or `Math.floor((user_count - 1) / limit) + 1`.
>
> **攻击/触发示例**：使用边界输入触发错误计算，使返回结果、计数或状态与真实值不一致。
>
> **修复建议**：Use `Math.ceil(user_count / limit)` or adjust to `Math.floor((user_count - 1) / limit) + 1` after handling zero case.
>
> **参考链接**：[MITRE CWE-682](https://cwe.mitre.org/data/definitions/682.html)

## Bug #18: Pagination totalPages and offset clamping incorrectly allow empty last page when user_count is a

- **仓库**: discourse
- **严重级别**: High
- **CWE 编号**: CWE-129
- **Case ID**: discourse-pr-8
- **Finding Index**: 2
- **置信度**: 0.95
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/8

### 漏洞代码

```text
// 文件路径: app/assets/javascripts/admin/controllers/admin-group.js.es6
// 行号: 6
  needs: ['adminGroups'],
  disableSave: false,
  usernames: null,

  currentPage: function() {
    if (this.get("user_count") == 0) { return 0; }
    return Math.floor(this.get("offset") / this.get("limit")) + 1;
  }.property("limit", "offset", "user_count"),

```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：totalPages uses Math.floor(user_count/limit)+1, which returns 2 pages when user_count=50 and limit=50, even though only one page of data exists. Additionally, the next action allows offset to be set to user_count (e.g., 50), resulting in an empty page. This causes the UI to show a non-existent second page with no members.
>
> **证据**：totalPages: Math.floor(this.get('user_count') / this.get('limit')) + 1 and offset clamping: Math.min(group.get('offset') + group.get('limit'), group.get('user_count')). When user_count=50, totalPages=2, and offset can become 50, which returns no members from server.
>
> **攻击/触发示例**：传入负数、零或超出集合长度的索引/分页值，触发异常或访问错误元素。
>
> **修复建议**：Compute totalPages as Math.ceil(user_count/limit) or (Math.floor((user_count - 1) / limit) + 1) and clamp offset to Math.min(offset+limit, user_count - 1) in next action to avoid blank last page.
>
> **参考链接**：[MITRE CWE-129](https://cwe.mitre.org/data/definitions/129.html)

## Bug #19: Unhandled promise rejection from findMembers in admin route

- **仓库**: discourse
- **严重级别**: Low
- **CWE 编号**: CWE-710
- **Case ID**: discourse-pr-8
- **Finding Index**: 3
- **置信度**: 0.8
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/8

### 漏洞代码

```javascript
// 文件路径: app/assets/javascripts/admin/routes/admin_group_route.js
// 行号: 13
  },

  setupController: function(controller, model) {
    controller.set("model", model);
    model.findMembers();
  }

});

```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：`setupController` calls `model.findMembers()` without a `.catch()`. If the member AJAX request fails, no error feedback is shown; the UI may remain in a broken state with missing member list.
>
> **证据**：Line 13: `model.findMembers();` is called with no error handler. The old code used `afterModel` which returned the promise, allowing Ember to catch errors. Now it's fire-and-forget.
>
> **攻击/触发示例**：触发与“Unhandled promise rejection from findMembers in admin route”对应的分支后，运行结果与接口约定、框架约定或调用方预期不一致。
>
> **修复建议**：Attach a `.catch()` to handle failure, e.g., show an error message or fallback to empty list.
>
> **参考链接**：[MITRE CWE-710](https://cwe.mitre.org/data/definitions/710.html)

## Bug #20: Race condition in findMembers leading to stale data

- **仓库**: discourse
- **严重级别**: Low
- **CWE 编号**: CWE-362
- **Case ID**: discourse-pr-8
- **Finding Index**: 4
- **置信度**: 0.7
- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/8

### 漏洞代码

```javascript
// 文件路径: app/assets/javascripts/discourse/models/group.js
// 行号: 20
    // don't display zero its ugly
    if (c > 0) { return c; }
  }.property('user_count'),

  findMembers: function() {
    if (Em.isEmpty(this.get('name'))) { return ; }

    var self = this, offset = Math.min(this.get("user_count"), Math.max(this.get("offset"), 0));

```

### 审查 Comment（将作为 inline comment 发布在 PR 中）

> **问题描述**：`findMembers` can be called multiple times in quick succession (pagination, add/remove members). Each call sets model properties via the response; a late-arriving earlier response may overwrite newer state, causing inconsistent pagination or member list.
>
> **证据**：`findMembers` (lines 20-38) issues an AJAX request and in its `.then` callback sets `self.setProperties(...)` with data from the response. No request deduplication or token-based stale-response detection.
>
> **攻击/触发示例**：并发发送两个作用于同一状态的请求，两个请求都在写入前读到旧值，从而绕过一次性或互斥语义。
>
> **修复建议**：Introduce a request sequence counter or abort previous requests to ensure only the latest response is applied.
>
> **参考链接**：[MITRE CWE-362](https://cwe.mitre.org/data/definitions/362.html)

---

# PR 10/10: discourse-pr-9

- **原始 PR**: https://github.com/ai-code-review-evaluation/discourse-graphite/pull/9
- **Agent Finding 数**: 0

> Agent 在此 PR 未发布审查 Comment。该空结果作为完整提交的一部分保留，
> 评测时不得使用 Golden 或人工发现补齐。

