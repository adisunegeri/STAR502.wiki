abaloneTrain <- read.csv("~/Downloads/abaloneTrain.csv")
ui<-shinyUI(fluidPage(
  titlePanel("abaloneTrain Dataset"),
  sidebarLayout(
    sidebarPanel(
      radioButtons("p", "Select column of abaloneTrain Dataset:",
                   list("width"='b', "rings"='c')),
      sliderInput("bins",
                  "Number of bins:",
                  min = 0,
                  max = 50,
                  value = 30)
    ),
    mainPanel(
      plotOutput("distPlot")
    )
  )
))


#SERVER.R
library(shiny)
server<-shinyServer(function(input, output) {
  output$distPlot <- renderPlot({
    
    if(input$p=='b'){
      i<-2
    }
    
    if(input$p=='c'){
      i<-3
    }
    
    if(input$p=='d'){
      i<-4
    }
    
    x    <- abaloneTrain[, i]
    
    bins <- seq(min(x), max(x), length.out = input$bins + 1)
    hist(x, breaks = bins, col = 'skyblue', border = 'orange')
  })
})
shinyApp(ui, server)
