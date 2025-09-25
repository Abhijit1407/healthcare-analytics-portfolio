# Healthcare Analytics Portfolio: Dual-Platform Dashboard

![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Shiny](https://img.shields.io/badge/Shiny-blue?style=for-the-badge&logo=RStudio&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=Tableau&logoColor=white)
![Healthcare](https://img.shields.io/badge/Domain-Healthcare-green?style=for-the-badge)

An comprehensive analytics project showcasing healthcare data visualization using both **R Shiny** and **Tableau**, demonstrating proficiency across different visualization platforms and approaches.

## 🎯 Project Overview

This portfolio project presents the same healthcare dataset analyzed through two different visualization platforms:
- **R Shiny**: Programming-based interactive web dashboard
- **Tableau**: GUI-based business intelligence dashboard

Both implementations address identical business questions while showcasing different technical approaches to data visualization and dashboard development.

## 📊 Business Questions Addressed

1. **Demographics**: What is the distribution of patient demographics (Age, Gender, Blood Type)?
2. **Medical Trends**: Which medical conditions are most common, and how do they relate to admission types?
3. **Financial Insights**: What is the distribution of billing amounts by admission type and insurance provider?
4. **Admission Trends**: What is the trend of hospital admissions over time?

## 📁 Dataset Information

- **Source**: Synthetic healthcare dataset
- **Size**: 55,500 patient records
- **Features**: 15 variables, including demographics, medical conditions, and billing information
- **Time Period**: Multi-year admission data
- **Key Variables**: Age, Gender, Blood Type, Medical Condition, Admission Type, Billing Amount, Insurance Provider

## 🛠️ Implementation Approaches

### R Shiny Dashboard
- **Technology Stack**: R, Shiny, ggplot2, plotly, shinydashboard
- **Approach**: Code-based, fully customizable
- **Strengths**: Complete control over functionality, version control friendly
- **Live Demo**: [Deployed Shiny App](your-shinyapps-link)

### Tableau Dashboard  
- **Technology Stack**: Tableau Desktop/Public
- **Approach**: Drag-and-drop visual analytics
- **Strengths**: Rapid prototyping, advanced analytics features
- **Live Demo**: [Tableau Public](your-tableau-public-link)

## 🚀 Getting Started

### R Shiny Version
```bash
# Clone the repository
git clone https://github.com/yourusername/healthcare-analytics-portfolio.git
cd healthcare-analytics-portfolio/rshiny-dashboard

# Install R dependencies
Rscript requirements/packages.R

# Run the application
Rscript -e "shiny::runApp('app.R')"
```

### Tableau Version
1. Download `tableau-dashboard/healthcare-dashboard.twbx`
2. Open with Tableau Desktop
3. View published version: [Tableau Public Link](your-link)

## 📈 Dashboard Features Comparison

| Feature | R Shiny | Tableau |
|---------|---------|---------|
| **Interactivity** | Custom reactive elements | Built-in filter actions |
| **Customization** | Full HTML/CSS control | Template-based styling |
| **Deployment** | Web servers, shinyapps.io | Tableau Server, Tableau Public |
| **Version Control** | Git-friendly code | Binary file format |
| **Analytics** | Custom R functions | Built-in statistical functions |
| **Learning Curve** | Requires R programming | Visual interface |

## 🎨 Design Philosophy

Both implementations follow consistent design principles:
- **Gestalt Principles**: Proximity, similarity, continuity
- **Color Psychology**: Consistent color schemes across platforms
- **Information Hierarchy**: Logical flow from demographics to insights
- **User Experience**: Intuitive navigation and clear visualizations

## 📊 Key Insights Discovered

### Demographic Patterns
- Gender distribution shows balanced patient population
- Age demographics reveal concentration in middle-aged groups
- Blood type distribution follows expected population patterns

### Medical Trends
- Emergency admissions correlate with specific conditions
- Seasonal patterns in admission types
- Age-related medical condition clustering

### Financial Analysis
- Significant billing variation across admission types
- Insurance provider impact on treatment costs
- Cost optimization opportunities identified

## 🔍 Technical Comparison

### Development Approach
- **R Shiny**: Bottom-up programming approach with full control
- **Tableau**: Top-down visual design with rapid iteration

### Maintenance Considerations
- **R Shiny**: Code maintainability, dependency management
- **Tableau**: Version compatibility, licensing considerations

### Scalability
- **R Shiny**: Horizontal scaling through server deployment
- **Tableau**: Enterprise scaling through Tableau Server

## 📚 Academic Context

**Course**: Data Visualization & Business Intelligence  
**Focus Areas**:
- Interactive dashboard development
- Healthcare domain expertise
- Multi-platform visualization skills
- Comparative technology analysis

## 🎓 Learning Outcomes

This project demonstrates:
- **Technical Versatility**: Proficiency in both code-based and GUI-based tools
- **Domain Knowledge**: Healthcare analytics and business intelligence
- **Design Thinking**: Consistent UX/UI across different platforms
- **Project Management**: Coordinated development across multiple tools

## 📋 Future Enhancements

### R Shiny Roadmap
- [ ] Predictive analytics integration
- [ ] Real-time data connections
- [ ] Advanced statistical modeling
- [ ] Mobile-responsive design

### Tableau Roadmap
- [ ] Advanced calculated fields
- [ ] Geographic mapping features
- [ ] Embedded analytics
- [ ] Automated reporting

## 📄 Project Documentation

- [Comparative Analysis](docs/comparative-analysis.md): Detailed comparison of both approaches
- [Design Rationale](docs/design-rationale.pdf): Academic design documentation  
- [Technical Documentation](docs/technical-specs.md): Implementation details

## 🌐 Live Demonstrations

- **R Shiny Dashboard**: [View Live Demo](your-shinyapps-link)
- **Tableau Dashboard**: [View on Tableau Public](your-tableau-public-link)

## 👤 Author

**Abhijit More**
- **LinkedIn**: [Your LinkedIn Profile]
- **Email**: [Your Email]  
- **Portfolio**: [Your Portfolio Website]

## 🏆 Skills Demonstrated

- Data Visualization (R, Tableau)
- Web Development (Shiny, HTML/CSS)
- Statistical Analysis
- Business Intelligence
- Healthcare Analytics
- Project Documentation
- Version Control (Git)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Course instructors for guidance on visualization principles
- Healthcare domain experts for business context
- R and Tableau communities for technical resources
- Peers for feedback and collaborative learning

---

*This project showcases the power of using multiple visualization platforms to tell the same data story, demonstrating both technical flexibility and comprehensive analytical thinking.*
