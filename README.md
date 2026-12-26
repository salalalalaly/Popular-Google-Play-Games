# Popular-Google-Play-Games
Predicting successful (or highly ranked) Google Play games
# 🎮 Predicting Mobile Game Success on Google Play

## 📱 About the Project

The Google Play Store gives mobile game developers access to a massive audience, but with so many games available, standing out is difficult.

This project explores how factors such as **game genre, price, target audience, user ratings, installs, and popularity** relate to a mobile game’s success.

## 🎯 Goal

The goal is to answer:

> **What characteristics contribute to a mobile game’s success on the Google Play Store, and how accurately can we predict whether a game will rank within the top 10 of its category?**

For this project, a game is considered **successful** if it ranks within the **top 10 games in its category**. This allows games to be compared with similar competitors rather than across completely different genres.

## 🌲 Modeling

Two **Random Forest classification models** were developed:

- **Baseline Model:** Used game characteristics without direct popularity measures.
- **Expanded Model:** Added popularity measures such as total ratings and installs.

The models were compared using metrics including **precision, recall, F1 score, and ROC-AUC** to evaluate how well they identified successful games.

## 💡 Why It Matters

Understanding what contributes to mobile game success can help developers make more informed decisions about:

- 🕹️ Game development
- 📣 Marketing strategy
- 👥 Target audiences
- 💬 User engagement
- 📈 Product positioning

## 📊 Data Sources

**Top Games on Google Play Store**  
Dave, Dhruvil. (2021). *Top Games on Google Play Store*. Kaggle.  
https://www.kaggle.com/datasets/dhruvildave/top-play-store-games

**Google Play Store Apps**  
Prakash, Gautham. (2021). *Google Play Store Apps*. Kaggle.  
https://www.kaggle.com/datasets/gauthamp10/google-playstore-apps
