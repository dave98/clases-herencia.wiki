Welcome to the clases-herencia wiki!
  
#include <iostream>

using namespace std;

//clase base

class Mamifero
{
private:
    int Edad;
    int Peso;

public:
    //constructor
    Mamifero(int _Edad=0, int _Peso=0){Edad = _Edad; Peso = _Peso;}
    //consultores
    int GetEdad() const{return Edad;}
    int GetPeso() const{return Peso;}
    //modificadores
    void SetEdad(int _Edad){Edad = _Edad;}
    void SetPeso(int _Peso){Peso = _Peso;}

    void Nadar(){cout << "Nadando...";}

};


//clase derivada

class Hombre : public Mamifero
{
public:
    void Hablar(){cout<<"Hablando...";}
};

class Perro : public Mamifero
{
    void Ladrar(){cout<< "Ladrando...";}
};

class Ballena : public Mamifero
{

};


int main()
{
    Hombre luis;
    luis.SetEdad(55);

    Ballena tgfa;
    tgfa.Nadar();

    cout <<"\n";
    cout << luis.GetEdad();
    return 0;

}