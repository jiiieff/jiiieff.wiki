This is my code!

I've been working hard at this...


```c++
std::string stripNonLettersOnly(std::string originale)
{
    // On travaille sur une copie de la chaîne
    std::string copie = originale;
    
    // On efface l'originale pour la rebâtir par la suite
    originale = "";
    
    for(int i=0; i < copie.size(); i++ )
    {
        if( (copie[i] >= 'a') && (copie[i] <= 'z') ||
            (copie[i] >= 'A') && (copie[i] <= 'Z'))
        {
        
            originale += copie[i];
        }
    }
    
    return originale;   
}
```