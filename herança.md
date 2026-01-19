#include <iostream>
#include <string>

using namespace std;


class Veiculo {
private:
    string marca;
    string modelo;
    double combustivel;       
    double capacidadeTanque;

public:
    Veiculo(string m, string mod, double cap)
        : marca(m), modelo(mod), combustivel(0), capacidadeTanque(cap) {} //cpntrutor do vaiculo  iniciar com 0 litros

    string getDescricao() const {
        return marca + " " + modelo;
    }

    void abastecer(double litros) {
        if (litros <= 0) {
            cout << "Erro: Quantidade inválida.\n";
            return;
        }
        if (combustivel + litros > capacidadeTanque) {
            combustivel = capacidadeTanque;
            cout << "Tanque cheio! (Excesso descartado)\n";
        } else {
            combustivel += litros;
        }
        cout << "Abastecido. Nivel atual: " << combustivel << "L\n";
    }

    virtual void mostrarDetalhes() const {
        cout << "Veiculo: " << getDescricao()
             << " | Combustivel: " << combustivel << "L\n";
    }

protected:
    double getCombustivel() const { return combustivel; }

    void gastarCombustivel(double valor) {
        combustivel -= valor;
        if (combustivel < 0)
            combustivel = 0;
    }
};


class Carro : public Veiculo {
private:
    int numPassageiros;

public:
    Carro(string m, string mod, double cap, int passageiros)
        : Veiculo(m, mod, cap), numPassageiros(passageiros) {}

    void mostrarDetalhes() const override {
        cout << "Carro: " << getDescricao()
             << " | Passageiros: " << numPassageiros
             << " | Combustivel: " << getCombustivel() << "L\n";
    }
};


class Camiao : public Veiculo {
private:
    double cargaMax; 

public:
    Camiao(string m, string mod, double cap, double carga)
        : Veiculo(m, mod, cap), cargaMax(carga) {}

    void viajar(float km) {
        double consumo = km * 0.5;

        if (getCombustivel() < consumo) {
            cout << "Combustivel insuficiente para viajar "
                 << km << " km.\n";
            return;
        }

        gastarCombustivel(consumo);
        cout << "Viagem concluida: " << km
             << " km | Combustivel restante: "
             << getCombustivel() << "L\n";
    }

    void mostrarDetalhes() const override {
        cout << "Camiao: " << getDescricao()
             << " | Carga Max: " << cargaMax << "t"
             << " | Combustivel: " << getCombustivel() << "L\n";
    }
};


int main() {
    Carro meuCarro("smart", "#1", 50, 5);
    Camiao meuCamiao("mercedes", "a320", 300, 20);

    

    
    meuCarro.abastecer(30);
    meuCarro.abastecer(-10);
    meuCarro.abastecer(5000);

    meuCarro.mostrarDetalhes();

    cout << endl;

    meuCamiao.abastecer(100);
    meuCamiao.viajar(50);
    meuCamiao.viajar(300);

    meuCamiao.mostrarDetalhes();

    return 0;
}
