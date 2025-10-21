# RijksmuseumExplorerUpdated

# 🏛️ Rijksmuseum Explorer

A professional iOS museum app built with SwiftUI that showcases Dutch Golden Age masterpieces from the Rijksmuseum collection.

## 📱 App Features

- **Real Artwork Data**: Authentic Rijksmuseum masterpieces with accurate historical information
- **Professional UI**: Clean, consistent design with perfectly sized images
- **Smart Search**: Find artworks by title, artist, or category
- **Category Filtering**: Browse by Paintings, Sculptures, Drawings, Ceramics
- **Haptic Feedback**: Professional user experience with tactile responses
- **Network Monitoring**: Handles offline states gracefully
- **Pull-to-Refresh**: Modern iOS patterns
- **Dark Mode Support**: Beautiful in any theme

## 🎨 App Preview

| Splash Screen | Main Gallery | Artwork Detail |
|---------------|--------------|----------------|
| Professional animated splash | Grid layout with consistent sizing | Detailed artwork information |

## 🛠️ Technical Features

- **Architecture**: MVVM with SwiftUI
- **API Integration**: Rijksmuseum REST API with fallback data
- **Image Handling**: AsyncImage with consistent sizing across all views
- **State Management**: Combine publishers
- **Navigation**: SwiftUI Navigation with custom back button
- **Haptics**: Taptic Engine integration throughout
- **Network**: URLSession with comprehensive error handling

## 📁 Project Structure

├── Models/
│ └── ArtObject.swift
├── ViewModels/
│ └── ArtObjectsViewModel.swift
├── Views/
│ ├── ContentView.swift
│ ├── ArtObjectDetailView.swift
│ ├── SplashScreenView.swift
│ └── Components/
│ ├── ArtObjectsGridView.swift
│ ├── LoadingView.swift
│ ├── ErrorView.swift
│ ├── EmptyStateView.swift
│ └── NetworkErrorView.swift
├── Services/
│ ├── RijksmuseumAPIService.swift
│ ├── HapticManager.swift
│ └── NetworkMonitor.swift
└── Resources/
└── Assets.xcassets


## 🚀 Installation & Setup

1. **Clone the repository**:
```bash
git clone https://github.com/MustafaHajMohammad/RijksmuseumExplorerUpdated.git
