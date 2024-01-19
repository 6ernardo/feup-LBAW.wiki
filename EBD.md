# EBD: Database Specification Component

## A4: Conceptual Data Model

The Conceptual Data Model contains the identification and description of the entities and relationships relevant to the database specification, and is here represented by a UML class diagram and a set of additional business rules.

### 1. Class diagram

![](https://i.imgur.com/7Z7BhoQ.png)

### 2. Additional Business Rules

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
|BR01|Self Reporting|An user can't report his own post|
|BR02|Following|An user can't follow his own account|
|BR03|Rating|A post's rating is equal to the number of upvotes minus the number of downvotes|
|BR04|Self-Rating|By default, the user will have his own posts upvoted|
|BR05|Comment/Answer timestamps|The timestamp for an answer must always be higher then the timestamp of the question it was posted on. The timestamp for a comment must always be higher then the timestamp of the question or answer it was posted on |
|BR06|Edited Question|An edited question must be adequately marked as such.|
|BR07|Delete Answer|Whenever an Answer is deleted the respective Comments should be deleted as well.|
|BR08|Delete Question|Whenever a Question is deleted the respective Answers (their comments) and the Question comments should be deleted as well.|
|BR09| One Time Report |A user can only report a specific question, comment or answer once. |
|BR10| User Score | An user's score is calculated base on the formula:  (1 + PV/TV) * (0.9*(NQ+NA) + 0.1*NC), where PV stands for Positive Votes and TV for Total Votes (under the user's posts), NQ for Number of Questions, NA for Number of Answers, and NC for Number of Comments posted by the user |

---


## A5: Relational Schema, validation and schema refinement

This artifact contains the Relational Schema obtained through mapping of the Conceptual Data Model. It includes the relation schema, in compact notation, as well as attributes, domains, primary and foreign keys, and the UNIQUE (UK), DEFAULT (DF), NOT NULL (NN) and CHECK (CK) integrity rules.

### 1. Relational Schema

| Relation reference | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R01 | user(<ins>user_id</ins>, name **NN**, email **UK NN**, password **NN**, profilePicture, score **NN DF** 0 **CK** score >= 0, moderator **NN DF** False)|
| R02 | admin(<ins>admin_id</ins>, email **NN UK**, password **NN**) |
| R03 | tag(<ins>tag_id</ins>, name **NN UK**, description)|
| R04 | question(<ins>question_id</ins>, author_id → User **NN**, title **NN**, description, timestamp **NN**, score **NN DF** 0) |
| R05 | question_tags(<ins>question_id</ins> → question, <ins>tag_id</ins> → tag) |
| R06 | answer(<ins>answer_id</ins>, author_id → user **NN**, question_id → question **NN**, description **NN**, timestamp **NN**, score **NN DF** 0, is_correct **NN DF** False) |
| R07 | comment_question(<ins>comment_id</ins>, author_id → user **NN**, question_id → question **NN**, content **NN**, timestamp **NN**, score **NN DF** 0 ) |
| R08 | comment_answer(<ins>comment_id</ins>, author_id → user **NN**, answer_id → answer **NN**, content **NN**, timestamp **NN**, score **NN DF** 0) |
| R09 | follow_question(<ins>user_id</ins> → user, <ins>question_id</ins> → question) |
| R10 | follow_tag(<ins>user_id</ins> → user, <ins>tag_id</ins> → tag)|
| R11 | follow_user(<ins>follower_id</ins> → user, <ins>following_id</ins> → user **CK** follower_id <> following_id) |
| R12 | badge(<ins>badge_id</ins>, name **NN UK**, description)|
| R13 | user_badges(<ins>user_id</ins> → user, <ins>badge_id</ins> → badge) |
| R14 | report_question(<ins>question_id</ins> → question **NN**, <ins>reporter_id</ins> → user **NN**, reason, timestamp **NN**) |
| R15 | report_answer(<ins>answer_id</ins> → answer **NN**, <ins>reporter_id</ins> → user **NN**, reason, timestamp **NN**) |
| R16 | report_comment_question(<ins>comment_id</ins> → comment_question **NN**, <ins>reporter_id</ins> → user **NN**, reason, timestamp **NN**) |
| R17 | report_comment_answer(<ins>comment_id</ins> → comment_answer **NN**, <ins>reporter_id</ins> → user **NN**, reason, timestamp **NN**) |
| R18 | user_vote_question(<ins>user_id</ins> → user, <ins>question_id</ins> → question, vote **NN CK** vote=1 OR vote=-1 ) |
| R19 | user_vote_answer(<ins>user_id</ins> → user, <ins>answer_id</ins> → answer, vote **NN CK** vote=1 OR vote=-1 ) |
| R20 | user_vote_comment_question(<ins>user_id</ins> → user, <ins>comment_id</ins> → comment_question, vote **NN CK** vote=1 OR vote=-1) |
| R21 | user_vote_comment_answer(<ins>user_id</ins> → user, <ins>comment_id</ins> → comment_answer, vote **NN CK** vote=1 OR vote=-1)|
| R22 | notification(<ins>notification_id</ins>, content **NN**, date **NN**, origin **NN** **CK** origin **IN** NotificationOrigin, user_id → user **NN**) |

### 2. Domains

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| NotificationOrigin | ENUM ('Question', 'Answer', 'Comment', 'Rating', 'Badge') |

### 3. Schema validation

| **TABLE R01**   | (user)               |
| --------------  | ---                |
| **Keys**        | { user_id }, { email }  |
| **Functional Dependencies:** |       |
| FD0101          | user_id → {email, name, password, profilePicture, score, moderator} |
| FD0102          | email → {user_id, name, password, profilePicture, score, moderator} |
| **NORMAL FORM** | BCNF               |

| **TABLE R02**   | (admin)               |
| --------------  | ---                |
| **Keys**        | { admin_id }, { email }  |
| **Functional Dependencies:** |       |
| FD0201          | admin_id → {email, password} |
| FD0202          | email → {admin_id, password} |
| **NORMAL FORM** | BCNF               |

| **TABLE R03**   | (tag)               |
| --------------  | ---                |
| **Keys**        | { tag_id }, { name }  |
| **Functional Dependencies:** |       |
| FD0301          | tag_id → {name, description} |
| FD0302          | name → {tag_id, description} |
| **NORMAL FORM** | BCNF               |


| **TABLE R04**   | (question)               |
| --------------  | ---                |
| **Keys**        | { question_id }  |
| **Functional Dependencies:** |       |
| FD0401          | question_id → {author_id, title, description, timestamp, score} |
| **NORMAL FORM** | BCNF               |

| **TABLE R05**   | (question_tags)              |
| --------------  | ---                |
| **Keys**        | { (question_id, tag_id)  |
| **Functional Dependencies:** |      none |
| **NORMAL FORM** | BCNF               |

| **TABLE R06**   | (answer)               |
| --------------  | ---                |
| **Keys**        | { answer_id }  |
| **Functional Dependencies:** |       |
| FD0601          | answer_id → {author_id, question_id, description, timestamp, score, is_correct} |
| **NORMAL FORM** | BCNF               |

| **TABLE R07**   | (comment_question)               |
| --------------  | ---                |
| **Keys**        | {comment_id}  |
| **Functional Dependencies:** |       |
| FD0701          | comment_id → {author_id, question_id, score} |
| **NORMAL FORM** | BCNF               |

| **TABLE R08**   | (comment_answer)               |
| --------------  | ---                |
| **Keys**        | {comment_id}  |
| **Functional Dependencies:** |       |
| FD0801          | comment_id → {author_id, answer_id, score} |
| **NORMAL FORM** | BCNF               |

| **TABLE R09**   | (follow_question)               |
| --------------  | ---                |
| **Keys**        | {user_id, question_id}  |
| **Functional Dependencies:** |       none|
| **NORMAL FORM** | BCNF               |

| **TABLE R10**   | (follow_tag)               |
| --------------  | ---                |
| **Keys**        | {user_id, tag_id}  |
| **Functional Dependencies:** |       none|
| **NORMAL FORM** | BCNF               |

| **TABLE R11**   | (follow_user)               |
| --------------  | ---                |
| **Keys**        | {follower_id, following_id}  |
| **Functional Dependencies:** |       none|
| **NORMAL FORM** | BCNF               |

| **TABLE 12**   | (badge)               |
| --------------  | ---                |
| **Keys**        | {badge_id}, {name}  |
| **Functional Dependencies:** |       |
| FD1201          | badge_id → {name, description} |
| FD1201          | name → {badge_id, description} |
| **NORMAL FORM** | BCNF               |

| **TABLE R13**   | (user_badges)               |
| --------------  | ---                |
| **Keys**        | {user_id, badge_id}  |
| **Functional Dependencies:** |       none|
| **NORMAL FORM** | BCNF               |

| **TABLE R14**   | (report_question)               |
| --------------  | ---                |
| **Keys**        | {(reporter_id, question_id)}  |
| **Functional Dependencies:** |       |
| FD0101          | (reporter_id, question_id)→ {timestamp} |
| **NORMAL FORM** | BCNF               |

| **TABLE R15**   | (report_answer)               |
| --------------  | ---                |
| **Keys**        | {(reporter_id, answer_id)}  |
| **Functional Dependencies:** |       |
| FD0101          | (reporter_id, answer_id)→ {timestamp} |
| **NORMAL FORM** | BCNF               |

| **TABLE R16**   | (report_comment_question)              |
| --------------  | ---                |
| **Keys**        | {(comment_id, reporter_id)}  |
| **Functional Dependencies:** |       |
| FD0101          | (reporter_id, comment_id)→ {timestamp} |
| **NORMAL FORM** | BCNF               |

| **TABLE R17**   | (report_comment_answer)              |
| --------------  | ---                |
| **Keys**        | {(comment_id, reporter_id)}  |
| **Functional Dependencies:** |       |
| FD0101          | (reporter_id, comment_id)→ {timestamp} |
| **NORMAL FORM** | BCNF               |

| **TABLE R18**   | (user_vote_question)               |
| --------------  | ---                |
| **Keys**        | {(user_id, question_id)}  |
| **Functional Dependencies:** |       |
| FD0101          | (user_id, question_id) → {vote} |
| **NORMAL FORM** | BCNF               |

| **TABLE R19**   | (user_vote_answer)               |
| --------------  | ---                |
| **Keys**        | {(user_id, answer_id)}  |
| **Functional Dependencies:** |       |
| FD0101          | (user_id, answer_id) → {vote} |
| **NORMAL FORM** | BCNF               |

| **TABLE R20**   | (user_vote_comment_question)               |
| --------------  | ---                |
| **Keys**        | {(user_id, comment_id)}  |
| **Functional Dependencies:** |       |
| FD0101          | (user_id, comment_id) → {vote} |
| **NORMAL FORM** | BCNF               |

| **TABLE R21**   | (user_vote_comment_answer)             |
| --------------  | ---                |
| **Keys**        | {(user_id, comment_id)}  |
| **Functional Dependencies:** |       |
| FD0101          | (user_id, comment_id) → {vote} |
| **NORMAL FORM** | BCNF               |

| **TABLE R22**   | (notification)               |
| --------------  | ---                |
| **Keys**        | {notification_id} |
| **Functional Dependencies:** |       |
| FD0101          | notification_id → {content, date, origin, user_id} |
| **NORMAL FORM** | BCNF               |

All relation schemas above are respecting both rules to be in Boyce-Codd Normal Form(BCNF) as the left side is always a super key of the relation and the table is in the 3rd Normal Form, therefore the relational schema is also in BCNF.

---


## A6: Indexes, triggers, transactions and database population

This artifact displays the database workload, integral for managing the performance of the platform; indexes, integral for improving the performance of select queries; triggers, which automate tasks on the database; transactions, which assure data integrity during operations; and the database schema.

### 1. Database Workload
 

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| --------------- | ------------- | ------------------------- | -------- |
| R01 | user| 10 k | 10  / day |
| R02 | admin | 10  | 1  / year |
| R03 | tag | 100  | 1  / month |
| R04 | question | 1 k  | 10  / day |
| R05 | question_tags | 1 k | 10  / day|
| R06 | answer | 1 k | 10  / day |
| R07 | comment_question |10 k |10  / day|
| R08 | comment_answer |10 k  |10  / day |
| R09 | follow_question |10 k  | 100 / day |
| R10 | follow_tag|10 k  | 100 / day |
| R11 | follow_user |10 k | 100 / day |
| R12 | badge| 100 | 1 / year |
| R13 | user_badges | 1 k | 1  / month |
| R14 | report_question | 100 | 1 / day |
| R15 | report_answer | 100 | 1 / day |
| R16 | report_comment_question | 100 | 1 / day |
| R17 | report_comment_answer | 100 | 1 / day |
| R18 | user_vote_question | 10 k | 10  / day |
| R19 | user_vote_answer | 10 k | 10  / day |
| R20 | user_vote_comment_question | 10 k | 10  / day |
| R21 | user_vote_comment_answer | 10 k | 10  / day |
| R22 | notification | 10 k | 100 / day |


### 2. Proposed Indices

#### 2.1. Performance Indices

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | question    |
| **Attribute**       | author_id   |
| **Type**            | Hash              |
| **Cardinality**     | Medium |
| **Clustering**      | No                |
| **Justification**   | Getting the question post history of a user is done frequently and by exact match. Many users will have multiple questions but frequent updates are expected so Hash without clustering is used.   |
~~~~sql
CREATE INDEX author_questions ON question (author_id);
~~~~
---


| **Index**           | IDX02                                  |
| ---                 | ---                                    |
| **Relation**        | notification    |
| **Attribute**       | user_id   |
| **Type**            | B-tree              |
| **Cardinality**     | Medium |
| **Clustering**      | No                |
| **Justification**   | The table is large and expects frequent updates and accesses, with exact match. Range queries may be useful.  |
~~~~sql
CREATE INDEX notification_user ON notification (user_id);
~~~~
---


| **Index**           | IDX03                                  |
| ---                 | ---                                    |
| **Relation**        | question_tags    |
| **Attribute**       | tag_id   |
| **Type**            | B-tree              |
| **Cardinality**     | Low |
| **Clustering**      | Yes                |
| **Justification**   | Getting all questions of a certain tag is done frequently for searches. Low cardinality so a good candidate for clustering.   |
~~~~sql
CREATE INDEX tag_question ON question_tags (tag_id);
~~~~
---

#### 2.2. Full-text Search Indices 



| **Index**           | IDX11                                  |
| ---                 | ---                                    |
| **Relation**        | question    |
| **Attribute**       | title, description   |
| **Type**            | GIN              |
| **Clustering**      | No                |
| **Justification**   | To provide full-text search features for question posts based on matching titles or description, the longer question. The indexed fields are not expected to change often so GIN search is adequate   |
~~~~sql
-- Add a column to the question table to store computed ts_vectors.
ALTER TABLE question
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
CREATE FUNCTION question_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.title), 'A') ||
         setweight(to_tsvector('english', NEW.description), 'B')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.title <> OLD.title OR NEW.description <> OLD.description) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.title), 'A') ||
             setweight(to_tsvector('english', NEW.description), 'B')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger before insert or update on the question table.
CREATE TRIGGER question_search_update
 BEFORE INSERT OR UPDATE ON question
 FOR EACH ROW
 EXECUTE PROCEDURE question_search_update();

-- Finally, create a GIN index for ts_vectors.
CREATE INDEX search_idx ON question USING GIN (tsvectors);
~~~~
---

### 3. Triggers

| **Trigger**      | TRIGGER01                              |
| ---              | ---                                    |
| **Description**  | A user can't report his own question, as stated in BR01 |
~~~~sql
CREATE FUNCTION question_own_report() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.reporter_id = (SELECT author_id FROM question WHERE question_id = NEW.question_id) THEN
        RAISE EXCEPTION 'A user is not allowed to report their own question';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;


CREATE TRIGGER TRIGGER01
BEFORE INSERT ON report_question
FOR EACH ROW
EXECUTE FUNCTION question_own_report();
~~~~
---

| **Trigger**      | TRIGGER02                             |
| ---              | ---                                    |
| **Description**  | A user can't report his own answer, as stated in BR01 |
~~~~sql
CREATE FUNCTION answer_own_report() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.reporter_id = (SELECT author_id FROM answer WHERE answer_id = NEW.answer_id) THEN
        RAISE EXCEPTION 'A user is not allowed to report their own answer';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;


CREATE TRIGGER TRIGGER02
BEFORE INSERT ON report_answer
FOR EACH ROW
EXECUTE FUNCTION answer_own_report();
~~~~
---

| **Trigger**      | TRIGGER03                              |
| ---              | ---                                    |
| **Description**  | A user can't report his own comment, as stated in BR01 |
~~~~sql
CREATE FUNCTION check_own_report_comment() RETURNS TRIGGER AS $$
BEGIN
    
    DECLARE
        table_name TEXT;
    BEGIN
        IF TG_RELNAME = 'report_comment_question' THEN
            table_name := 'comment_question';
        ELSIF TG_RELNAME = 'report_comment_answer' THEN
            table_name := 'comment_answer';
        END IF;

        IF NEW.reporter_id = (SELECT author_id FROM table_name WHERE comment_id = NEW.comment_id) THEN
            RAISE EXCEPTION 'A user is not allowed to report their own comment';
        END IF;

        RETURN NEW;
    END;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER TRIGGER03
BEFORE INSERT ON report_comment_question
FOR EACH ROW
EXECUTE FUNCTION check_own_report_comment();
~~~~
---

| **Trigger**      | TRIGGER04                              |
| ---              | ---                                    |
| **Description**  | A user can't follow his own account, as stated in BR02 |
~~~~sql
CREATE FUNCTION check_own_follow_user() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.follower_id = NEW.following_id THEN
        RAISE EXCEPTION 'A user is not allowed to follow their own account';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;


CREATE TRIGGER TRIGGER04
BEFORE INSERT ON follow_user
FOR EACH ROW
EXECUTE FUNCTION check_own_follow_user();
~~~~
---

| **Trigger**      | TRIGGER05                              |
| ---              | ---                                    |
| **Description**  | A post’s rating is equal to the number of upvotes minus the number of downvotes, as stated in BR03 |
~~~~sql
CREATE FUNCTION update_post_rating() RETURNS TRIGGER AS $$
DECLARE
    upvote_count INT;
    downvote_count INT;
    rating INT;
BEGIN
    DECLARE
        table_name TEXT;
    BEGIN
        IF TG_RELNAME = 'user_vote_question' THEN
            table_name := 'question';
        ELSIF TG_RELNAME = 'user_vote_answer' THEN
            table_name := 'answer';
        END IF;

        SELECT COUNT(*) INTO upvote_count
        FROM table_name
        WHERE NEW.question_id = table_name.question_id AND NEW.vote = 1;

        SELECT COUNT(*) INTO downvote_count
        FROM table_name
        WHERE NEW.question_id = table_name.question_id AND NEW.vote = -1;

        -- rating
        rating := upvote_count - downvote_count;

        -- update the post's rating
        UPDATE table_name
        SET score = rating
        WHERE NEW.question_id = table_name.question_id;

        RETURN NEW;
    END;
END;
$$ LANGUAGE plpgsql;


CREATE TRIGGER TRIGGER05
AFTER INSERT ON user_vote_question
FOR EACH ROW
EXECUTE FUNCTION update_post_rating();
~~~~
---

| **Trigger**      | TRIGGER06                              |
| ---              | ---                                    |
| **Description**  | By default, the user will have his own question upvoted, as stated in BR04 |
~~~~sql
CREATE FUNCTION upvote_own_question() RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO user_vote_question (user_id, question_id, vote)
    VALUES (NEW.author_id, NEW.question_id, 1);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;


CREATE TRIGGER TRIGGER06
AFTER INSERT ON question
FOR EACH ROW
EXECUTE FUNCTION upvote_own_question();
~~~~
---

| **Trigger**      | TRIGGER07                              |
| ---              | ---                                    |
| **Description**  | By default, the user will have his own answer upvoted, as stated in BR04 |
~~~~sql
CREATE OR REPLACE FUNCTION upvote_own_answer() RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO user_vote_answer (user_id, answer_id, vote)
    VALUES (NEW.author_id, NEW.answer_id, 1);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER TRIGGER07
AFTER INSERT ON answer
FOR EACH ROW
EXECUTE FUNCTION upvote_own_answer();
~~~~


| **Trigger**      | TRIGGER08                              |
| ---              | ---                                    |
| **Description**  | The timestamp for an answer must always be higher then the timestamp of the question it was posted on, as stated in BR05 |
~~~~sql
CREATE OR REPLACE FUNCTION enforce_answer_timestamp() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.timestamp <= (SELECT timestamp FROM question WHERE question_id = NEW.question_id) THEN
        RAISE EXCEPTION 'Answer timestamp must be higher than the question timestamp';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;


CREATE TRIGGER TRIGGER08
BEFORE INSERT ON answer
FOR EACH ROW
EXECUTE FUNCTION enforce_answer_timestamp();
~~~~

| **Trigger**      | TRIGGER09                              |
| ---              | ---                                    |
| **Description**  | The timestamp for a comment must always be higher then the timestamp of the question it was posted on, as stated in BR05 |
~~~~sql
CREATE FUNCTION enforce_comment_question_timestamp() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.timestamp <= (SELECT timestamp FROM question WHERE question_id = NEW.question_id) THEN
        RAISE EXCEPTION 'Comment timestamp must be higher than the question timestamp';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER TRIGGER09
BEFORE INSERT ON comment_question
FOR EACH ROW
EXECUTE FUNCTION enforce_comment_question_timestamp();
~~~~

| **Trigger**      | TRIGGER10                              |
| ---              | ---                                    |
| **Description**  | The timestamp for a comment must always be higher then the timestamp of the answer it was posted on, as stated in BR05 |
~~~~sql
CREATE FUNCTION enforce_comment_answer_timestamp() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.timestamp <= (SELECT timestamp FROM answer WHERE answer_id = NEW.answer_id) THEN
        RAISE EXCEPTION 'Comment timestamp must be higher than the answer timestamp';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER TRIGGER10
BEFORE INSERT ON comment_answer
FOR EACH ROW
EXECUTE FUNCTION enforce_comment_answer_timestamp();
~~~~

| **Trigger**      | TRIGGER11                              |
| ---              | ---                                    |
| **Description**  | Whenever an Answer is deleted the respective Comments should be deleted as well, as stated in BR07 |
~~~~sql
CREATE FUNCTION delete_answer_comments() RETURNS TRIGGER AS $$
BEGIN
    DELETE FROM comment_answer
    WHERE answer_id = OLD.answer_id;
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER TRIGGER11
AFTER DELETE ON answer
FOR EACH ROW
EXECUTE FUNCTION delete_answer_comments();
~~~~


| **Trigger**      | TRIGGER12                              |
| ---              | ---                                    |
| **Description**  | Whenever a Question is deleted the respective Answers should be deleted as well, as stated in BR08 |
~~~~sql
CREATE OR REPLACE FUNCTION delete_associated_answers() RETURNS TRIGGER AS $$
BEGIN
    DELETE FROM answer
    WHERE question_id = OLD.question_id;
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER TRIGGER12
AFTER DELETE ON question
FOR EACH ROW
EXECUTE FUNCTION delete_associated_answers();
~~~~

| **Trigger**      | TRIGGER13                              |
| ---              | ---                                    |
| **Description**  | Whenever a Question is deleted the respective Comments should be deleted as well, as stated in BR08 |
~~~~sql
CREATE FUNCTION delete_question_comments() RETURNS TRIGGER AS $$
BEGIN
    DELETE FROM comment_question
    WHERE question_id = OLD.question_id;
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER TRIGGER13
AFTER DELETE ON question
FOR EACH ROW
EXECUTE FUNCTION delete_question_comments();
~~~~

| **Trigger**      | TRIGGER14                              |
| ---              | ---                                    |
| **Description**  | A user can only report a specific question once, as stated in BR09 |
~~~~sql
CREATE FUNCTION question_unique_report() RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM report_question
        WHERE question_id = NEW.question_id AND reporter_id = NEW.reporter_id
    ) THEN
        RAISE EXCEPTION 'A user can only report a specific question once';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER TRIGGER14
BEFORE INSERT ON report_question
FOR EACH ROW
EXECUTE FUNCTION question_unique_report();
~~~~

| **Trigger**      | TRIGGER15                              |
| ---              | ---                                    |
| **Description**  | A user can only report a specific answer once, as stated in BR09 |
~~~~sql
CREATE FUNCTION answer_unique_report() RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM report_answer
        WHERE answer_id = NEW.answer_id AND reporter_id = NEW.reporter_id
    ) THEN
        RAISE EXCEPTION 'A user can only report a specific answer once';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER TRIGGER15
BEFORE INSERT ON report_answer
FOR EACH ROW
EXECUTE FUNCTION answer_unique_report();
~~~~

| **Trigger**      | TRIGGER16                              |
| ---              | ---                                    |
| **Description**  | A user can only report a specific comment once, as stated in BR09 |
~~~~sql
CREATE FUNCTION comment_unique_report() RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM report_comment_answer
        WHERE comment_id = NEW.comment_id AND reporter_id = NEW.reporter_id
    ) THEN
        RAISE EXCEPTION 'A user can only report a specific comment once';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER TRIGGER16
BEFORE INSERT ON report_comment_answer
FOR EACH ROW
EXECUTE FUNCTION comment_unique_report();
~~~~


### 4. Transactions
 
> Transactions needed to assure the integrity of the data.  

|   Transaction | TRAN01                  |
| --------------- | ----------------------------------- |
| Description | Retrieve the top 10 questions for main page|
| Justification   | The transaction is needed in order to ensure that the questions data remains consistent troughout the operation. It´s READ ONLY because it only uses Select |
| Isolation level | SERIALIZABLE READ ONLY |
~~~sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT question.question_id, question.title, question.description, question.timestamp, users.name AS author_name
FROM question
JOIN users ON question.author_id = users.user_id
WHERE now() < question.timestamp
GROUP BY question.question_id, users.name
ORDER BY question.score
LIMIT 10;

END TRANSACTION;                               
~~~


|   Transaction | TRAN02                  |
| --------------- | ----------------------------------- |
| Description | Search questions by exact match |
| Justification   | The transaction is needed in order to prevent changes to the questions or users tables from  affecting the search results in the middle of the operation. The isolation level is READ COMMITTED to ensure that the search results are consistent even if concurrent transactions occur|
| Isolation level | READ COMMITTED |
|
~~~sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

SELECT question.question_id, question.title, question.description, question.timestamp, users.name AS author_name
FROM question
INNER JOIN users ON question.author_id = users.user_id
WHERE question.title = '$search_inp'
OR question.description = '$search_inp';

END TRANSACTION;                            
~~~

|   Transaction | TRAN03                  |
| --------------- | ----------------------------------- |
| Description | Browse questions by tag |
| Justification   | The transaction is needed in order to prevent discrepancies that could occur if other operations modify the question or tag tables at the same time. It's READ ONLY because it only uses Select|
| Isolation level | SERIALIZABLE READ ONLY |
|
~~~sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT question.question_id, question.title, question.description, question.timestamp, users.name AS author_name
FROM question
INNER JOIN users ON question.author_id = users.user_id
INNER JOIN question_tags ON question_tags.question_id = question.question_id
INNER JOIN tag ON question_tags.tag_id = tag.tag_id
WHERE tag.name = '$tag_name'
AND now() < question.timestamp
LIMIT 10;

END TRANSACTION;                          
~~~

## Annex A. SQL Code



### A.1. Database schema

The source code can also be found in the following links: [creation.sql](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2381/-/blob/main/database/creation.sql), [indices.sql](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2381/-/blob/main/database/indices.sql), [populate.sql](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2381/-/blob/main/database/populate.sql), [triggers.sql](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2381/-/blob/main/database/triggers.sql).


~~~~sql
-----------------------------------------
-- Types
-----------------------------------------

CREATE TYPE NotificationOrigin AS ENUM ('Question', 'Answer', 'Comment', 'Rating', 'Badge');

-----------------------------------------
-- Tables
-----------------------------------------

CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    profilePicture VARCHAR(255),
    score INT NOT NULL DEFAULT 0,
    moderator BOOLEAN NOT NULL DEFAULT false
);

CREATE TABLE admin (
    admin_id SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
);

CREATE TABLE tag (
    tag_id SERIAL PRIMARY KEY ,
    name VARCHAR(255) NOT NULL UNIQUE,
    description TEXT
);

CREATE TABLE question (
    question_id SERIAL PRIMARY KEY,
    author_id INT NOT NULL,
    title TEXT NOT NULL,
    description TEXT,
    timestamp TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    score INT NOT NULL DEFAULT 0,
    FOREIGN KEY (author_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE question_tags (
    question_id INT,
    tag_id INT,
    PRIMARY KEY (question_id, tag_id),
    FOREIGN KEY (question_id) REFERENCES question(question_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tag(tag_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE answer (
    answer_id SERIAL PRIMARY KEY,
    author_id INT NOT NULL,
    question_id INT NOT NULL,
    description TEXT NOT NULL,
    timestamp TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    score INT NOT NULL DEFAULT 0,
    FOREIGN KEY (author_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (question_id) REFERENCES question(question_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE comment_question (
    comment_id SERIAL PRIMARY KEY,
    author_id INT NOT NULL,
    question_id INT NOT NULL,
    content TEXT NOT NULL,
    timestamp TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    score INT NOT NULL DEFAULT 0,
    FOREIGN KEY (author_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (question_id) REFERENCES question(question_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE comment_answer (
    comment_id SERIAL PRIMARY KEY,
    author_id INT NOT NULL,
    answer_id INT NOT NULL,
    content TEXT NOT NULL,
    timestamp TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    score INT NOT NULL DEFAULT 0,
    FOREIGN KEY (author_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (answer_id) REFERENCES answer(answer_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE follow_question (
    user_id INT,
    question_id INT,
    PRIMARY KEY (user_id, question_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (question_id) REFERENCES question(question_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE follow_tag (
    user_id INT,
    tag_id INT,
    PRIMARY KEY (user_id, tag_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tag(tag_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE follow_user (
    follower_id INT,
    following_id INT,
    PRIMARY KEY (follower_id, following_id),
    FOREIGN KEY (follower_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (following_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE badge (
    badge_id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL UNIQUE,
    description TEXT
);

CREATE TABLE user_badges (
    user_id INT,
    badge_id INT,
    PRIMARY KEY (user_id, badge_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (badge_id) REFERENCES badge(badge_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE report_question (
    report_id SERIAL PRIMARY KEY,
    question_id INT NOT NULL,
    reporter_id INT NOT NULL,
    reason TEXT,
    timestamp TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (question_id) REFERENCES question(question_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (reporter_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE report_answer (
    report_id SERIAL PRIMARY KEY,
    answer_id INT NOT NULL,
    reporter_id INT NOT NULL,
    reason TEXT,
    timestamp TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (answer_id) REFERENCES answer(answer_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (reporter_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE report_comment_question (
    report_id SERIAL PRIMARY KEY,
    comment_id INT NOT NULL,
    reporter_id INT NOT NULL,
    reason TEXT,
    timestamp TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (comment_id) REFERENCES comment_question(comment_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (reporter_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE report_comment_answer (
    report_id SERIAL PRIMARY KEY,
    comment_id INT NOT NULL,
    reporter_id INT NOT NULL,
    reason TEXT,
    timestamp TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (comment_id) REFERENCES comment_answer(comment_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (reporter_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE user_vote_question (
    user_id INT NOT NULL,
    question_id INT NOT NULL,
    vote INT NOT NULL CHECK (vote=1 OR vote=-1),
    PRIMARY KEY (user_id, question_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (question_id) REFERENCES question(question_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE user_vote_answer (
    user_id INT NOT NULL,
    answer_id INT NOT NULL,
    vote INT NOT NULL CHECK (vote=1 OR vote=-1),
    PRIMARY KEY (user_id, answer_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (answer_id) REFERENCES answer(answer_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE user_vote_comment_question (
    user_id INT NOT NULL,
    comment_id INT NOT NULL,
    vote INT NOT NULL CHECK (vote=1 OR vote=-1),
    PRIMARY KEY (user_id, comment_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (comment_id) REFERENCES comment_question(comment_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE user_vote_comment_answer (
    user_id INT NOT NULL,
    comment_id INT NOT NULL,
    vote INT NOT NULL CHECK (vote=1 OR vote=-1),
    PRIMARY KEY (user_id, comment_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (comment_id) REFERENCES comment_answer(comment_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE notification (
    notification_id SERIAL PRIMARY KEY,
    content VARCHAR(255) NOT NULL,
    date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    TYPE NotificationOrigin NOT NULL,
    user_id INT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE ON UPDATE CASCADE
);
~~~~



### A.2. Database population

~~~~sql
-----------------------------------------
-- Populate the database
-----------------------------------------

insert into users (name, email, password, profilePicture, score, moderator) values ('bbramwell0', 'bcampling0@mediafire.com', '$2a$04$LJX3bXsgpe6uiBbIeua8VOCrc0yNyO8da1nxldqiRM8lMiwwBIheu', 'http://dummyimage.com/228x100.png/dddddd/000000', 2080, false);
insert into users (name, email, password, profilePicture, score, moderator) values ('rbaty1', 'ddrinkhill1@unc.edu', '$2a$04$hgMl3PxYRSZLAx2JFDKJHee2A50kXIzklrKo3r4W9CgCiFthTVAo.', 'http://dummyimage.com/209x100.png/dddddd/000000', 1204, false);
insert into users (name, email, password, profilePicture, score, moderator) values ('dmoberley2', 'bshackel2@java.com', '$2a$04$96wR53STe0mMUSv5SUJVo.Po1mm8Nt8iuC08f4/qfBOYmMWZ2qkVK', 'http://dummyimage.com/126x100.png/ff4444/ffffff', 2044, true);
insert into users (name, email, password, profilePicture, score, moderator) values ('rbaitson3', 'lriddeough3@arstechnica.com', '$2a$04$HxUQmcfEj9NMP.IMAeTfoeYeTh5NiLdL1em.7/RYqA8.nR4Z9PTvS', 'http://dummyimage.com/155x100.png/5fa2dd/ffffff', 3303, false);
insert into users (name, email, password, profilePicture, score, moderator) values ('dtosney4', 'sgrace4@jiathis.com', '$2a$04$7eFAWlYIamTwLLiIDukyI.hUA.obhr7MxIi99Gc5y5tj0kEHJmOFO', 'http://dummyimage.com/198x100.png/dddddd/000000', 583, false);
insert into users (name, email, password, profilePicture, score, moderator) values ('dforde5', 'zedney5@toplist.cz', '$2a$04$4Uo/jTV.oHV5CNTk6eMZi.p36SUdbD4QXjiQpK36rxbWCy9aFBS3W', 'http://dummyimage.com/118x100.png/5fa2dd/ffffff', 2414, false);
insert into users (name, email, password, profilePicture, score, moderator) values ('dnangle6', 'sdirand6@cbc.ca', '$2a$04$yI8Jy6Q7l8KgpGSHFR7pR.oAZUtWWLpVYEvfiy9aG9B1yVOrQaoUG', 'http://dummyimage.com/191x100.png/cc0000/ffffff', 3493, false);
insert into users (name, email, password, profilePicture, score, moderator) values ('aegginton7', 'vcatley7@woothemes.com', '$2a$04$g7vjUyNa5X46vYSlkjCNMuzOU.fMabhZNf91BVGMeqsqirN//hbT6', 'http://dummyimage.com/125x100.png/cc0000/ffffff', 4777, false);
insert into users (name, email, password, profilePicture, score, moderator) values ('apendleberry8', 'jetchingham8@google.fr', '$2a$04$/JRu6HVFxK/egbeHOeOPVO9nWXKsK4t.YJ8mD/hJLdsUgQ1f9VP5W', 'http://dummyimage.com/185x100.png/5fa2dd/ffffff', 1176, true);
insert into users (name, email, password, profilePicture, score, moderator) values ('plapides9', 'rmanford9@uol.com.br', '$2a$04$Qs4dZE..UZb6VLNs9zTQUu1WMXDI3nSJFwBVibI0I7V0dyDmrjb72', 'http://dummyimage.com/183x100.png/5fa2dd/ffffff', 3917, false);

--- etc...

~~~~

---


## Revision history

No changes were made.

***
GROUP2381, 24/10/2023

* Nuno Penafort, up202008405
* Bernardo Campos, up202006056
* José Silva , up201906576
* Mª Leonor Beirão, up201806798 (Editor)