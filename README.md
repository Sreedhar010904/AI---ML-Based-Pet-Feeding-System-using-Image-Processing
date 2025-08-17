# AI & ML Based Pet Feeding System using Image Processing

## 🐾 Project Overview

This project implements an intelligent pet feeding system that uses Convolutional Neural Networks (CNN) and image processing to automatically identify different types of pets and provide personalized feeding recommendations. The system can recognize various pet breeds including dogs, cats, birds, reptiles, amphibians, and small mammals.

## ✨ Features

- **Multi-Pet Recognition**: Identifies 60+ different pet breeds and species
- **CNN-based Classification**: Uses deep learning for accurate pet identification
- **Personalized Feeding Recommendations**: Provides detailed feeding guidelines for each pet type
- **User-Friendly GUI**: Intuitive Tkinter-based interface
- **Real-time Image Processing**: Processes uploaded images for instant classification
- **Training Visualization**: Displays training accuracy and loss graphs
- **Comprehensive Reports**: Generates detailed classification reports with precision, recall, and F1 scores

## 🐕 Supported Pet Categories

### Dogs
- Golden Retriever, Labrador Retriever, German Shepherd, Beagle, Bulldog, Boxer, Great Dane, Rottweiler, Poodle, Cocker Spaniel, Dachshund, Miniature Schnauzer, Shih Tzu, Yorkshire Terrier, French Bulldog

### Cats
- Persian, Siamese, Maine Coon, British Shorthair, American Shorthair, Russian Blue, Bengal, Ragdoll, Scottish Fold, Sphynx, Burmese, Himalayan, Egyptian Mau, Devon Rex, Abyssinian, Serval Cats

### Birds
- African Grey Parrot, Cockatoo, Cockatiel, Hyacinth Macaws, Lovebird, Quaker Parrot, Pionus Parrot, Parrotlet, Canary, Finch, Budgerigar, Bourke's Parakeet

### Reptiles & Amphibians
- Bearded Dragon, Leopard Gecko, Crested Gecko, Green Iguana, Chameleon, Monitor Lizards, Horned Toads, American Toad, Red-eyed Tree Frog, White's Tree Frog, Poison Dart Frogs, African Dwarf Frog, Frogs with Tadpoles, Salamander, Eastern Newt, Axolotls

### Small Mammals
- Hamsters, Gerbils, Mice, Rats, Guinea Pigs, Rabbits, Hedgehogs, Ferrets, Chinchillas, Sugar Gliders, Prairie Dogs, Wallabies, Degus, Horses, Fox

## 🛠️ Technology Stack

- **Python 3.x**
- **TensorFlow 1.14.0** - Deep learning framework
- **Keras 2.3.1** - High-level neural network API
- **OpenCV 4.1.1** - Computer vision library
- **NumPy 1.21.6** - Numerical computing
- **Pandas 1.3.5** - Data manipulation
- **Matplotlib 3.1.1** - Data visualization
- **Scikit-learn 1.0.2** - Machine learning utilities
- **Tkinter** - GUI framework

## 📋 Prerequisites

- Python 3.7 or higher
- pip package manager
- Sufficient disk space for dataset and model storage
- Recommended: GPU support for faster training (optional)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd "73.AI & ML BASED PET FEEDING SYSTEM USING IMAGE PROCESSING"
   ```

2. **Navigate to the source code directory**
   ```bash
   cd "SOURCE CODE/AI & ML Based Pet Feeding System using Image Processing"
   ```

3. **Install required dependencies**
   ```bash
   pip install numpy==1.21.6
   pip install pandas==1.3.5
   pip install matplotlib==3.1.1
   pip install Keras==2.3.1
   pip install tensorflow==1.14.0
   pip install h5py==2.10.0
   pip install protobuf==3.16.0
   pip install scikit-learn==1.0.2
   pip install seaborn==0.10.1
   pip install opencv-python==4.1.1.26
   pip install opencv-contrib-python==4.3.0.36
   ```

   **Or install all at once:**
   ```bash
   pip install -r requirements.txt
   ```

## 🎯 Usage

### Running the Application

1. **Start the main application**
   ```bash
   python Main.py
   ```

   **Or use the batch file (Windows):**
   ```bash
   run.bat
   ```

### Step-by-Step Workflow

1. **Upload Pet Dataset**
   - Click "Upload Pet Dataset" button
   - Select the directory containing pet images organized by breed/species
   - The system will load and analyze the dataset

2. **Preprocess Dataset**
   - Click "Preprocess Dataset" to normalize and shuffle the data
   - Images are resized to 32x32 pixels and normalized

3. **Train & Test Split**
   - Click "Train & Test Split" to divide data (80% training, 20% testing)

4. **Train CNN Algorithm**
   - Click "Train CNN Algorithm" to start model training
   - Training progress and metrics will be displayed
   - Model weights are automatically saved

5. **View Training Graph**
   - Click "Training Graph" to visualize training accuracy and loss

6. **Pet Classification & Feeding System**
   - Click "Pet Classification & Feeding System"
   - Select an image from the testImages folder
   - View classification results and feeding recommendations

## 📁 Project Structure

```
SOURCE CODE/
└── AI & ML Based Pet Feeding System using Image Processing/
    ├── Main.py                 # Main application file
    ├── testtrain.py           # Training script
    ├── requirements.txt       # Python dependencies
    ├── run.bat               # Windows batch file
    ├── output.html           # Generated classification reports
    ├── DatasetLink.txt       # Dataset information
    ├── model/                # Trained models and data
    ├── food/                 # Feeding guidelines for each pet
    ├── testImages/           # Test images for classification
    └── Dataset/              # Training dataset
```

## 🧠 Model Architecture

The CNN model consists of:
- **Input Layer**: 32x32x3 RGB images
- **Convolutional Layers**: 2 conv layers with ReLU activation
- **MaxPooling Layers**: 2 pooling layers for dimensionality reduction
- **Flatten Layer**: Converts feature maps to 1D vector
- **Dense Layers**: 256 neurons with ReLU activation
- **Output Layer**: Softmax activation for multi-class classification

## 📊 Performance Metrics

The system provides comprehensive evaluation metrics:
- **Accuracy**: Overall classification accuracy
- **Precision**: True positive rate for each class
- **Recall**: Sensitivity for each class
- **F1-Score**: Harmonic mean of precision and recall

## 🍽️ Feeding System Features

For each identified pet, the system provides:
- **Age-appropriate feeding guidelines**
- **Commercial food recommendations**
- **Homemade diet considerations**
- **Raw food diet information (BARF)**
- **Portion control guidelines**
- **Nutritional balance indicators**
- **Health monitoring tips**

## 🔧 Customization

### Adding New Pet Breeds

1. Add pet images to the dataset directory
2. Create corresponding feeding guide in the `food/` directory
3. Retrain the model with the updated dataset

### Modifying Model Parameters

Edit the CNN architecture in `Main.py`:
- Change filter sizes and counts
- Adjust dense layer neurons
- Modify training epochs and batch size

## 📝 Dataset Requirements

- **Image Format**: JPG, PNG, JPEG
- **Image Size**: Any size (automatically resized to 32x32)
- **Organization**: Images organized in folders by pet breed/species
- **Quality**: Clear, well-lit images for better accuracy

## 🐛 Troubleshooting

### Common Issues

1. **Import Errors**: Ensure all dependencies are installed with correct versions
2. **Memory Issues**: Reduce batch size or image resolution
3. **Training Slow**: Consider using GPU acceleration
4. **Poor Accuracy**: Increase training data or adjust model parameters

### System Requirements

- **RAM**: Minimum 4GB (8GB recommended)
- **Storage**: 2GB free space for models and datasets
- **OS**: Windows, macOS, or Linux

## 📄 License

This project is developed for educational and research purposes.

## 👥 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Check the troubleshooting section
- Review the code comments
- Create an issue in the repository

## 🔮 Future Enhancements

- Real-time video processing
- Mobile application integration
- Cloud-based model deployment
- Additional pet species support
- Advanced feeding schedule management
- Integration with smart feeders

---

**Note**: This system is designed for educational purposes. Always consult with a veterinarian for professional pet care advice. 