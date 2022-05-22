Feature: downloading information on recently played Spotify tracks

Scenario: Eric requests information on tracks played before 2022-05-13
    Given Eric listened to songs before 2022-05-13
    When he requests the 10 most recent songs he played prior to that date
    Then the system returns the name, the artist, the date at which the song was played
         and the timestamp of up to 10 songs Eric played before that date ordered by recency

Scenario: Eric requests information on tracks played after 2022-05-13
    Given Eric listened to songs after 2022-05-13
    When he requests the 10 songs he played right after that date
    Then the system returns the name, the artist, the date at which the song was played
         and the timestamp of up to 10 songs Eric played right after 2022-05-13 ordered by descending recency

Scenario: Eric saves the tracks he requested in the database
