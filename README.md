# 📊 Social Media Analytics | SQL + GenAI

A data analytics mini-project exploring social media activity, engagement, hashtags, influencers, and audience behavior using **SQL**, with **Generative AI (GenAI)** assisting query development, debugging, and optimization.

**Project by:** Faisal Khan  
**Database:** `Social_Media`  
**Scope:** 14 SQL analyses (10 core questions + 4 bonus analyses), charts, and business recommendations.

## 🎯 Project Objectives

- Identify the most active users and most-liked posts.
- Analyze posting patterns and engagement across countries.
- Explore hashtags, followers, and influencer activity.
- Find inactive users and opportunities to improve engagement.
- Practice writing more accurate and efficient SQL queries.

## 🗂️ Dataset Overview

The database contains **7,000 records across 7 tables**, with **1,000 rows in each table**:

| Table | Rows | Purpose |
| --- | ---: | --- |
| `users` | 1,000 | User profiles |
| `posts` | 1,000 | Published posts |
| `likes` | 1,000 | Likes on posts |
| `comments` | 1,000 | Comments on posts |
| `followers` | 1,000 | Follower relationships |
| `hashtags` | 1,000 | Hashtag details |
| `post_hashtags` | 1,000 | Relationships between posts and hashtags |

## 🔍 Analysis Covered

1. Most active users by posts and comments
2. Most-liked posts
3. Countries with the highest average likes per post
4. Trending hashtags
5. Top influencers by follower count
6. Followers who never like or comment
7. Engagement score by hashtag
8. Busiest posting hours and weekdays
9. Users with no posts, likes, or comments
10. Countries with the most influencers

**Bonus analyses:** engagement per post by user, mutual followers, hashtags used by top influencers, and country-level engagement rankings.

## 📈 Key Findings

| Metric | Finding |
| --- | --- |
| Total users | 1,000 |
| Total posts | 1,000 |
| Total likes + comments | 2,000 |
| Average interactions per post | 2 |
| Users with no posts | 363 |
| Users with no posts, likes, or comments | 47 |
| Followers who never like or comment | 85 |
| Most likes on a single post | 6 (three posts tied) |
| Busiest posting hour | 5 AM (54 posts) |
| Busiest weekday | Tuesday (153 posts) |

**Interpretation:** Engagement is spread relatively evenly, with no single viral post dominating. The 47 inactive users and 85 silent followers highlight possible audiences for re-engagement efforts.

> **Note:** These observations describe the project dataset and are not general findings about all social media platforms. Small group sizes can make country-level averages unstable.

## 💡 Business Recommendations

- Design onboarding campaigns for inactive users.
- Test engagement prompts for followers who rarely interact.
- Experiment with commonly used hashtags, including `#year`, `#population`, and `#identify`.
- Explore collaborations with micro-influencers identified in the analysis.
- Evaluate post timing and monitor changes in engagement.

## 🛠️ Tools and Techniques

- **SQL** for joins, filtering, aggregation, subqueries, common table expressions (CTEs), and ranking.
- **Charts and dashboards** for communicating results.
- **GenAI** for query drafting, debugging assistance, and optimization ideas, with results validated against the dataset.

### Important SQL Lesson

Joining raw `likes` and `comments` tables directly can multiply rows when a post has multiple likes and comments. To avoid inflated engagement counts, **aggregate likes and comments separately by `post_id` before joining** the results.

## 📁 Project Files

- `Social_Media_Analytics_group3_with_charts.pptx` — project presentation containing analysis questions, SQL examples, charts, findings, and recommendations.

*The presentation is the source for this README. Database exports and executable `.sql` scripts are not included in the supplied project materials.*

## 👤 Author

**Faisal Khan**  
SQL • Data Analysis • Business Insights
